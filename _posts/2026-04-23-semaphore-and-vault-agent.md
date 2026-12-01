---
layout: post
title: "Securing semaphore UI with HashiCorp Vault Agent"
date: 2026-04-23 07:10:00 +0000
categories: [cloud,automation]
tags: [docker,openbao,vault,semaphore]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "Combine semaphore UI pro with Hashicorp Vault instance as sidecar container to level-up your security"
---

> **TL;DR** — Semaphore Pro lets you offload secret storage from its internal database to an external HashiCorp Vault instance. Combine this with Vault Agent running as a sidecar and you get short-lived, automatically-renewed tokens, full audit trails, and zero static credentials in your container environment.

---

## Why the default secret storage is a risk surface

By default, Semaphore encrypts secrets at rest in its database using a symmetric key configured via `SEMAPHORE_ACCESS_KEY_ENCRYPTION`. This is acceptable for small deployments, but it introduces a classic single-point-of-failure pattern:

- **Database backup = credential leak.** A compromised backup exposes every SSH key, password, and API token stored in Semaphore — provided the attacker also recovers the encryption key (which is often in the same compose file or `.env`).
- **Static encryption key.** The master key does not rotate unless you explicitly trigger a re-encryption cycle. Long-lived keys are a liability in regulated environments.
- **No audit trail per secret.** Semaphore's database does not record who accessed which key, when, and from which task. Vault does.
- **Blast radius.** A vulnerability in Semaphore itself (SSRF, SQLi, RCE) gives an attacker access to all stored credentials in one shot.

Moving secrets to Vault addresses all four issues. Semaphore never holds plaintext values — it retrieves them from Vault at task execution time and discards them immediately after.

---

## Architecture overview

```
┌─────────────────────────────────────────────┐
│  Docker host (or Kubernetes pod)            │
│                                             │
│  ┌──────────────┐    token file    ┌──────────────────┐
│  │ Vault Agent  │ ───────────────► │  Semaphore Pro   │
│  │  (sidecar)   │  /secrets/token  │                  │
│  └──────┬───────┘                  └────────┬─────────┘
│         │ auto-auth (AppRole / K8s / AWS)   │ KV read
│         │                                   │
└─────────┼───────────────────────────────────┼─────────┘
          │                                   │
          ▼                                   ▼
   ┌─────────────┐                   ┌─────────────┐
   │  HashiCorp  │◄──────────────────│  HashiCorp  │
   │  Vault      │   same cluster    │  Vault      │
   └─────────────┘                   └─────────────┘
```

**Key points:**

- Vault Agent authenticates to Vault using a non-secret method (AppRole, Kubernetes ServiceAccount, AWS IAM, etc.).
- It writes a short-lived Vault token to a file on a shared volume.
- Semaphore reads that file at startup and on every secret lookup — it never stores the token itself.
- When the token expires, Vault Agent renews it transparently. Semaphore sees no interruption.

---

## Prerequisites

| Component | Version |
|-----------|---------|
| Semaphore Pro | ≥ 2.16 |
| HashiCorp Vault | ≥ 1.12 |
| Docker Compose | ≥ 2.x |

> **Subscription note:** HashiCorp Vault secret storage is a **Semaphore Pro** feature. It is not available in the open-source edition. You need a valid Pro license configured via `SEMAPHORE_PRO_LICENSE` (or the equivalent config key).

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
  secret_id_ttl=0   # non-expiring secret-id; rotate via CI/CD
```

Retrieve the credentials:

```bash
vault read auth/approle/role/semaphore/role-id
# → role_id: <ROLE_ID>

vault write -f auth/approle/role/semaphore/secret-id
# → secret_id: <SECRET_ID>
```

Store `<ROLE_ID>` and `<SECRET_ID>` securely — these are the only long-lived credentials in the chain.

### 4. Pre-populate secrets (optional but recommended)

If you want Vault to be the authoritative source from the start:

```bash
# Store an SSH private key
vault kv put semaphore/ansible-ssh-key \
  private_key=@/path/to/id_ed25519

# Store a login credential
vault kv put semaphore/db-password \
  login="deploy" \
  password="s3cr3t"
```

---

## Tutorial: Vault Agent sidecar

### 5. Write the Vault Agent configuration

```hcl
# /etc/vault-agent/config.hcl

vault {
  address = "https://vault.internal:8200"
}

auto_auth {
  method {
    type = "approle"
    config = {
      role_id_file_path   = "/etc/vault-agent/role-id"
      secret_id_file_path = "/etc/vault-agent/secret-id"
      remove_secret_id_file_after_reading = false
    }
  }

  sink {
    type = "file"
    config = {
      path = "/secrets/token"
      mode = 0640
    }
  }
}

# Optional: renew the token before it expires
# Vault Agent handles this automatically when token_renew_window is set
```

Place `<ROLE_ID>` in `/etc/vault-agent/role-id` and `<SECRET_ID>` in `/etc/vault-agent/secret-id`. These files should be mounted from a secret (Kubernetes `Secret`, Docker Swarm `secret`, or an encrypted volume — never baked into the image).

### 6. Docker Compose integration

Below is the relevant section of a `docker-compose.yml` that wires Vault Agent and Semaphore Pro together. The source repository at `https://github.com/AlphaJerboa/secure-infra-toolkit/tree/main/stacks/semaphore-vault-agent` provides the full compose file and supporting configuration.

```yaml
services:

  vault-agent:
    image: hashicorp/vault:1.17
    command: ["vault", "agent", "-config=/etc/vault-agent/config.hcl"]
    volumes:
      - vault-agent-cfg:/etc/vault-agent:ro   # role-id, secret-id, config.hcl
      - semaphore-secrets:/secrets             # shared token sink
    restart: unless-stopped
    cap_drop: [ALL]

  semaphore:
    image: semaphoreui/semaphore-pro:latest
    depends_on:
      - vault-agent
    environment:
      SEMAPHORE_DB_DIALECT: sqlite
      SEMAPHORE_ACCESS_KEY_ENCRYPTION: "${ACCESS_KEY_ENCRYPTION}"
      SEMAPHORE_SECRETS_PATH: /secrets         # must match the sink path directory
      SEMAPHORE_PRO_LICENSE: "${PRO_LICENSE}"
    volumes:
      - semaphore-secrets:/secrets             # same shared volume
      - semaphore-data:/var/lib/semaphore
    ports:
      - "3000:3000"

volumes:
  vault-agent-cfg:
  semaphore-secrets:
  semaphore-data:
```

**Critical:** `SEMAPHORE_SECRETS_PATH` must point to the directory containing the token file. Semaphore refuses to read token files outside this path as a path-traversal mitigation.

---

## Tutorial: Connecting Semaphore to Vault

### 7. Configure the Vault connection in Semaphore

In the Semaphore UI, go to **Settings → Integrations → Secret Storages** and add a new HashiCorp Vault storage with:

| Field | Value |
|-------|-------|
| URL | `https://vault.internal:8200` |
| Mount | `semaphore` |
| Token source | **File** |
| Token file path | `/secrets/token` |

Save and verify the connection — Semaphore will attempt a token lookup against Vault.

### 8. Store a secret in Vault via the Key Store UI

1. Navigate to **Key Store** in any Semaphore project.
2. Click **New Key**.
3. Fill in the key name and type (SSH, Login with Password, etc.).
4. Under **Storage**, select **HashiCorp Vault**.
5. Enter the **Vault path** (e.g., `ansible-ssh-key`) — this is relative to the configured mount.
6. Save.

Semaphore will write the secret to `semaphore/data/ansible-ssh-key` in Vault. The Semaphore database stores only the path reference — never the secret value.

### 9. Variable Groups with Vault

Variable Groups (environment variable sets) can also be backed by Vault. When editing a Variable Group, select **HashiCorp Vault** as the storage type and provide a folder path. Semaphore will read all key-value pairs under that Vault path and inject them into the task execution environment.

---

## Security considerations

**Token file permissions.** The shared volume between Vault Agent and Semaphore must have restrictive permissions. The sink block `mode = 0640` combined with matching UID/GID between the two containers prevents other processes from reading the token.

**No static tokens.** Vault Agent renews tokens automatically before they expire. The `token_max_ttl` acts as a hard ceiling — after that, Vault Agent re-authenticates using AppRole and obtains a fresh token. This limits the window of exposure if the token file is ever read by an unintended process.

**Audit logging.** Enable Vault's file or syslog audit backend. Every secret read by Semaphore generates an audit log entry with the token accessor, the path accessed, and a timestamp. This gives you a per-secret access trail that Semaphore's database cannot provide.

```bash
vault audit enable file file_path=/var/log/vault/audit.log
```

**Least-privilege policy.** The example policy above grants write access so that Semaphore can create secrets from the UI. In environments where secrets are managed externally (Terraform, CI/CD), restrict the policy to `["read"]` only and disable Vault storage writes in Semaphore.

**Secret isolation per project.** Use Vault namespaces (Vault Enterprise) or separate mount paths per Semaphore project to enforce blast-radius containment. An AppRole scoped to `semaphore/project-a/*` cannot read secrets under `semaphore/project-b/*`.

**TLS everywhere.** Always configure Vault with a trusted TLS certificate. Set `VAULT_SKIP_VERIFY=false` and never disable certificate validation in production — a MITM between Semaphore and Vault exposes every secret in transit.

---

## Comparison: database storage vs. Vault Agent

| Attribute | Database (default) | Vault + Agent |
|-----------|-------------------|---------------|
| Secrets at rest | Encrypted in DB | Stored in Vault only |
| Token lifetime | Static (env var) | Short-lived, auto-renewed |
| Audit trail | None | Per-read Vault audit log |
| Rotation | Manual re-encryption | Vault dynamic secrets |
| Backup risk | High (key + data co-located) | Low (Vault is separate system) |
| Operational complexity | Low | Medium |
| Requires Pro license | No | **Yes** |

---

## References

- [Semaphore Pro — HashiCorp Vault Key Store](https://semaphoreui.com/docs/user-guide/key-store/hashicorp-vault)
- [Semaphore v2.16 Release Notes](https://semaphoreui.com/releases/semaphore-v2_16)
- [HashiCorp Vault Agent documentation](https://developer.hashicorp.com/vault/docs/agent-and-proxy/agent)
- [Vault AppRole Auth Method](https://developer.hashicorp.com/vault/docs/auth/approle)
- [Source deployment files](https://github.com/AlphaJerboa/secure-infra-toolkit/tree/main/stacks/semaphore-vault-agent)
