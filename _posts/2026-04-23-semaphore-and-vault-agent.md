---
layout: post
title: "Securing Semaphore UI with HashiCorp Vault Agent"
date: 2026-04-23 07:10:00 +0000
categories: [cloud,automation]
tags: [docker,openbao,vault,semaphore]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "Securing Semaphore UI with HashiCorp Vault, using Vault Agent as a sidecar"
---

> **TL;DR** — With a Pro license, Semaphore UI can offload secret storage from its internal database to an external HashiCorp Vault instance. Combine this with Vault Agent running as a sidecar and you get short-lived, automatically-renewed tokens, full audit trails, and no static Vault token in your container environment.
>
> Everything below should also work with OpenBao, the API-compatible open-source fork of Vault.

---

## Why the default secret storage is a risk surface

By default, Semaphore UI encrypts secrets at rest in its database using a symmetric key configured via `SEMAPHORE_ACCESS_KEY_ENCRYPTION`. This is acceptable for small deployments, but it introduces a classic single-point-of-failure pattern:

- **Database backup = credential leak.** A compromised backup exposes every SSH key, password, and API token stored in Semaphore — provided the attacker also recovers the encryption key (which is often in the same compose file or `.env`).
- **Static encryption key.** The master key does not rotate unless you explicitly trigger a re-encryption cycle. Long-lived keys are a liability in regulated environments.
- **No audit trail per secret.** Semaphore's database does not record who accessed which key, when, and from which task. Vault does.
- **Blast radius.** A vulnerability in Semaphore itself (SSRF, SQLi, RCE) gives an attacker access to all stored credentials in one shot.

Moving secrets to Vault reduces three of these four issues: backups no longer contain the secrets, rotation is managed in Vault, and every access is audited. The blast radius is reduced only if you also use per-project mounts and policies (see *Secret isolation per project* below). Semaphore does not keep the secret values in its database — it retrieves them from Vault when a task needs them.

---

## Architecture overview

```
┌───────────────────────────────────────────────────────┐
│  Docker host                                          │
│                                                       │
│  ┌──────────────┐   token file    ┌────────────────┐  │
│  │ Vault Agent  │ ──────────────► │  Semaphore UI  │  │
│  │  (sidecar)   │  /vault/token/  │ (Pro license)  │  │
│  └──────┬───────┘      token      └───────┬────────┘  │
│         │                                 │           │
└─────────┼─────────────────────────────────┼───────────┘
          │ auto-auth (AppRole)             │ KV read/write
          ▼                                 ▼
   ┌─────────────────────────────────────────────────┐
   │                 HashiCorp Vault                 │
   └─────────────────────────────────────────────────┘
```

**Key points:**

- Vault Agent authenticates to Vault using a machine auth method (AppRole, Kubernetes ServiceAccount, cloud IAM). This example uses AppRole.
- It writes a short-lived Vault token to a file on a shared volume.
- Semaphore reads the token from that file when it talks to Vault — the token is not stored in its configuration or database.
- Vault Agent renews the token automatically and re-authenticates when `token_max_ttl` is reached.

---

## Prerequisites

| Component | Version |
|-----------|---------|
| Semaphore UI (Pro license) | ≥ 2.16 |
| HashiCorp Vault | ≥ 1.12 |
| Docker Compose | ≥ 2.x |

> **License note:** Vault secret storage requires a Semaphore **Pro** license. Pro is a license, not a separate image: Community and Pro both use the `semaphoreui/semaphore` image, and Pro features are activated with `SEMAPHORE_SUBSCRIPTION_KEY` or `SEMAPHORE_SUBSCRIPTION_KEY_FILE` (see the [license documentation](https://semaphoreui.com/docs/admin-guide/license)).

---

## Tutorial: Vault configuration

### 1. Enable the KV v2 secrets engine

```bash
vault secrets enable -path=semaphore kv-v2
```

This creates a dedicated mount for Semaphore secrets, isolating them from other workloads.

### 2. Write a Vault policy

Create a policy that grants Semaphore read/write access only to its own mount path:

```hcl
# semaphore-policy.hcl
path "semaphore/data/*" {
  capabilities = ["create", "read", "update", "delete"]
}

path "semaphore/metadata/*" {
  capabilities = ["list", "delete"]
}
```

Apply the policy:

```bash
vault policy write semaphore-policy semaphore-policy.hcl
```

> For read-only mode (Vault as source of truth, secrets pre-populated externally), restrict to `["read"]` only.

### 3. Configure AppRole authentication

AppRole is the recommended auth method for machine-to-machine workloads without a cloud IAM provider.

```bash
# Enable AppRole
vault auth enable approle

# Create a role bound to the semaphore policy
vault write auth/approle/role/semaphore \
  token_policies="semaphore-policy" \
  token_ttl=1h \
  token_max_ttl=4h \
  secret_id_ttl=720h \
  secret_id_bound_cidrs="10.0.0.0/24" \
  token_bound_cidrs="10.0.0.0/24"
```

The secret-id expires after 30 days, so plan its rotation (for example from CI/CD). The CIDR bindings (`10.0.0.0/24` is only an example) restrict where the secret-id and the resulting tokens can be used from: set them to the network Vault sees the agent connecting from.

Retrieve the credentials:

```bash
vault read auth/approle/role/semaphore/role-id
# → role_id: <ROLE_ID>

vault write -f auth/approle/role/semaphore/secret-id
# → secret_id: <SECRET_ID>
```

Store `<ROLE_ID>` and `<SECRET_ID>` securely — these are the longest-lived credentials in the chain. To avoid exposing the secret-id along the way, you can use response wrapping: request it with `vault write -wrap-ttl=5m -f auth/approle/role/semaphore/secret-id`, hand over the single-use wrapping token, and unwrap it (`vault unwrap <WRAPPING_TOKEN>`) on the Docker host.

### 4. Pre-populate secrets (optional but recommended)

If you want Vault to be the authoritative source from the start:

```bash
# Store an SSH private key
vault kv put semaphore/ansible-ssh-key \
  private_key=@/path/to/id_ed25519

# Store a login credential (the password is read from stdin, so it
# does not end up in your shell history or the process list)
vault kv put semaphore/db-password \
  login="deploy" \
  password=-
```

`password=@/path/to/file` works too if the value is already in a file.

---

## Tutorial: Vault Agent sidecar

### 5. Write the Vault Agent configuration

```hcl
# vault-agent.hcl (mounted at /vault/config/agent.hcl)

vault {
  address = "https://vault.example.com"
  tls_config {
    ca_cert = "/usr/local/share/ca-certificates/ca.example.com.crt"
  }
}

auto_auth {
  method "approle" {
    config = {
      role_id_file_path   = "/run/secrets/vault_role_id"
      secret_id_file_path = "/run/secrets/vault_secret_id"
      # Compose secrets are read-only, so this must stay false
      remove_secret_id_file_after_reading = false
    }
  }

  sink "file" {
    config = {
      path = "/vault/token/token"
      mode = 0640
    }
  }
}
```

Vault Agent renews the token automatically and re-authenticates when `token_max_ttl` is reached; no extra setting is needed.

Place `<ROLE_ID>` in `secrets/role_id` and `<SECRET_ID>` in `secrets/secret_id` (mode `600`). They are mounted into the agent as Compose file secrets under `/run/secrets/` — no Swarm needed. On Kubernetes, use a `Secret` instead. Either way, never bake them into the image.

### 6. Docker Compose integration

Below is a simplified excerpt of the `docker-compose.yml` that wires Vault Agent and Semaphore UI together. The source repository at `https://github.com/AlphaJerboa/secure-infra-toolkit/tree/main/stacks/semaphore-vault-agent` provides the full compose file (MySQL database, remote runner, healthchecks, email settings) and supporting configuration.

```yaml
services:

  vault-agent:
    image: hashicorp/vault:1.21.4
    entrypoint: vault
    command: agent -config=/vault/config/agent.hcl
    environment:
      VAULT_ADDR: "https://vault.example.com"
      VAULT_CACERT: "/usr/local/share/ca-certificates/ca.example.com.crt"
    secrets:
      - vault_role_id     # mounted at /run/secrets/vault_role_id
      - vault_secret_id   # mounted at /run/secrets/vault_secret_id
    volumes:
      - ./vault-agent.hcl:/vault/config/agent.hcl:ro
      - vault_token:/vault/token    # shared: token written here
      - /usr/local/share/ca-certificates:/usr/local/share/ca-certificates:ro
    restart: unless-stopped

  semaphore:
    image: semaphoreui/semaphore:v2.17.26   # same image for Community and Pro
    ports:
      - "443:3000"
    depends_on:
      - vault-agent
    environment:
      TZ: "UTC"
      SEMAPHORE_WEB_ROOT: "https://semaphore.example.com"
      SEMAPHORE_TLS_ENABLED: "True"
      SEMAPHORE_TLS_CERT_FILE: "/run/secrets/cert_file"
      SEMAPHORE_TLS_KEY_FILE: "/run/secrets/key_file"
      SEMAPHORE_SECRETS_PATH: "/vault"  # the token file must be inside this directory
      # Pro features (including Vault storage) are activated by the license key
      SEMAPHORE_SUBSCRIPTION_KEY_FILE: "/run/secrets/semaphore_license"
    secrets:
      - cert_file
      - key_file
      - semaphore_license
    volumes:
      - semaphore_data:/var/lib/semaphore
      - vault_token:/vault/token:ro     # shared: semaphore only reads
    restart: unless-stopped

volumes:
  semaphore_data:
  vault_token:  # shared between vault-agent (writer) and semaphore (reader)

secrets:
  semaphore_license:
    file: ./secrets/semaphore_license  # Pro license key (never committed)
  cert_file:
    file: /etc/ssl/localcerts/semaphore.example.com.crt
  key_file:
    file: /etc/ssl/localcerts/semaphore.example.com.key
  vault_role_id:
    file: ./secrets/role_id
  vault_secret_id:
    file: ./secrets/secret_id
```

Semaphore serves its UI over TLS directly (`SEMAPHORE_TLS_ENABLED`), published on port 443. The license, certificate and AppRole credentials are all Compose file secrets, mounted read-only under `/run/secrets/`.

**Critical:** `SEMAPHORE_SECRETS_PATH` must point to a directory containing the token file — here `/vault`, with the token at `/vault/token/token`. Semaphore does not read token files outside this path.

---

## Tutorial: Connecting Semaphore to Vault

### 7. Configure the Vault connection in Semaphore

In the Semaphore UI, add a new HashiCorp Vault secret storage (menu and field labels may vary between versions; see the [Semaphore documentation](https://semaphoreui.com/docs/user-guide/key-store/hashicorp-vault)). You will need:

- the Vault URL: `https://vault.example.com`
- the KV mount: `semaphore`
- the token, read from the file written by Vault Agent: `/vault/token/token`

Save and check that Semaphore can reach Vault with that token.

### 8. Store a secret in Vault via the Key Store UI

1. Navigate to the **Key Store** in any Semaphore project.
2. Create a new key.
3. Fill in the key name and type (SSH, Login with Password, etc.).
4. Select the Vault secret storage instead of the database.
5. Enter the Vault path (e.g., `ansible-ssh-key`) — this is relative to the configured mount.
6. Save.

Semaphore will write the secret to `semaphore/data/ansible-ssh-key` in Vault. The Semaphore database stores only the path reference — never the secret value.

### 9. Variable Groups with Vault

Variable Groups (environment variable sets) can also be backed by Vault. When editing a Variable Group, select the Vault storage and provide a folder path. Semaphore will read all key-value pairs under that Vault path and inject them into the task execution environment.

---

## Security considerations

**Token file permissions.** The shared volume between Vault Agent and Semaphore must have restrictive permissions. The sink block `mode = 0640` limits the token file to its owner and group. Make sure the Semaphore process can still read it — for example by running both containers with a matching UID/GID via `user:` — and that no other container mounts the `vault_token` volume.

**No static tokens.** Vault Agent renews tokens automatically before they expire. The `token_max_ttl` acts as a hard ceiling — after that, Vault Agent re-authenticates using AppRole and obtains a fresh token. This limits the window of exposure if the token file is ever read by an unintended process.

**Audit logging.** Enable Vault's file or syslog audit backend. Every secret read by Semaphore generates an audit log entry with the token accessor, the path accessed, and a timestamp. This gives you a per-secret access trail that Semaphore's database cannot provide.

```bash
vault audit enable file file_path=/var/log/vault/audit.log
```

**Least-privilege policy.** The example policy above grants write access so that Semaphore can create secrets from the UI. In environments where secrets are managed externally (Terraform, CI/CD), restrict the policy to `["read"]` only and disable Vault storage writes in Semaphore.

**Secret isolation per project.** Use Vault namespaces (Vault Enterprise) or separate mount paths per Semaphore project to enforce blast-radius containment. An AppRole scoped to `semaphore/project-a/*` cannot read secrets under `semaphore/project-b/*`.

**TLS everywhere.** Always configure Vault with a trusted TLS certificate (with a private CA, provide it through `tls_config { ca_cert = ... }` / `VAULT_CACERT`, as above). Set `VAULT_SKIP_VERIFY=false` and never disable certificate validation in production — a MITM between Semaphore and Vault exposes every secret in transit.

---

## Comparison: database storage vs. Vault Agent

| Attribute | Database (default) | Vault + Agent |
|-----------|-------------------|---------------|
| Secrets at rest | Encrypted in DB | Stored in Vault only |
| Token lifetime | Static (env var) | Short-lived, auto-renewed |
| Audit trail | None | Per-read Vault audit log |
| Rotation | Manual re-encryption | Versioned KV; rotation managed in Vault |
| Backup risk | High (key + data co-located) | Low (Vault is separate system) |
| Operational complexity | Low | Medium |
| Requires Pro license | No | **Yes** |

---

## References

- [Semaphore UI license documentation](https://semaphoreui.com/docs/admin-guide/license)
- [Semaphore UI — HashiCorp Vault Key Store](https://semaphoreui.com/docs/user-guide/key-store/hashicorp-vault)
- [Semaphore v2.16 Release Notes](https://semaphoreui.com/releases/semaphore-v2_16)
- [HashiCorp Vault Agent documentation](https://developer.hashicorp.com/vault/docs/agent-and-proxy/agent)
- [Vault AppRole Auth Method](https://developer.hashicorp.com/vault/docs/auth/approle)
- [Source deployment files](https://github.com/AlphaJerboa/secure-infra-toolkit/tree/main/stacks/semaphore-vault-agent)
