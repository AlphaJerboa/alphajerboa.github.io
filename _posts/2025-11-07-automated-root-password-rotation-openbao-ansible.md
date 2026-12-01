---
layout: post
title: "Automated Root Password Rotation with OpenBao and Ansible"
date: 2025-11-07 07:35:00 +0000
categories: [security, automation]
tags: [ansible, openbao]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "Password management with OpenBao and Ansible"
---

## Overview

This workflow automates root password rotation across server fleets using OpenBao for secrets management and Ansible for deployment. The system generates cryptographically secure passwords, stores both plaintext and hashed versions in OpenBao, then deploys OS-appropriate hashes via Ansible.

## Architecture

### Password Generation and Storage

The bash script <https://github.com/AlphaJerboa/secure-infra-toolkit/blob/main/scripts/openbao-root-password-rotation.sh> performs three key operations:

1. **Password Generation**: Creates 24-character passwords (`PASSWORD_LENGTH`) from a 67-symbol set (`A-Za-z0-9,._#-`) using `/dev/urandom`
2. **Hash Generation**: Produces both SHA-512 (`openssl passwd -6`) and yescrypt (`mkpasswd -m yescrypt`) hashes with random salts (Python's `crypt` module, used in a first version, was removed in Python 3.13)
3. **OpenBao Storage**: Stores secrets in a hierarchical structure in the KV v2 mount (`KV_MOUNT`, default `kv`):
   - `servers/<hostname>/passwords`: Current (`root_password`) and previous (`root_old_password`) plaintext passwords
   - `servers/<hostname>/hashes`: SHA-512 and yescrypt hashes (`root_sha512`, `root_yescrypt`)

Requirements: an authenticated `bao` (or `vault`) CLI, `jq`, `openssl` and `mkpasswd` (from the `whois` package). Host names passed to the script must match Ansible's `inventory_hostname_short`.

```bash
# Usage
export VAULT_ADDR=https://openbao.example.com
bao login
./openbao-root-password-rotation.sh web-server-01 db-server-02
```

The CLI form of the resulting paths is, for example, `bao kv get -mount=kv servers/web-server-01/hashes`.

### Hash Type Selection by OS Version

Use Ansible variables to select the appropriate hash algorithm based on Debian version:

| OS Version | Hash Type | Reason |
|------------|-----------|--------|
| Debian 10  | SHA-512   | libcrypt lacks yescrypt (available from Debian 11 via libxcrypt) |
| Debian 11+ | yescrypt  | Modern password hashing standard |

Note that Debian 10 is end-of-life, and Debian 11 LTS ended in August 2026: keep the SHA-512 path only for hosts you cannot upgrade yet.

The `default_hash_type` variable in version-specific var files controls this selection.

```console
$ grep default_hash_type: vars/debian*.yml
vars/debian-10.yml:default_hash_type: sha512
vars/debian-11.yml:default_hash_type: yescrypt
vars/debian-12.yml:default_hash_type: yescrypt
vars/debian-13.yml:default_hash_type: yescrypt
```

### Ansible Deployment Workflow

**Step 1: Authentication**

Ansible authenticates to OpenBao using userpass authentication:

```text
{%raw%}
POST {{ openbao_url }}/v1/auth/userpass/login/{{ openbao_username }}
{%endraw%}
```

For unattended automation, consider the AppRole auth method instead of userpass.

**Step 2: Secret Retrieval**

The playbook retrieves secrets dynamically based on inventory hostname and OS-specific hash type:

```yaml
{%raw%}
vault_path: "{{ vault_kv_path }}/servers/{{ inventory_hostname_short }}/hashes"
value_name: "root_{{ default_hash_type }}"
{%endraw%}
```

The KV v2 HTTP API requires `data/` after the mount name, so `vault_kv_path` is `kv/data`. This constructs paths like:
- `kv/data/servers/web-server-01/hashes` → `root_yescrypt` (Debian 11+)
- `kv/data/servers/legacy-01/hashes` → `root_sha512` (Debian 10)

Define the root hashes location in `vars/all.yml`:

```console
$ grep -B1 -A3 vault_secrets vars/all.yml
```

```yaml
{%raw%}
vault_kv_path: kv/data
vault_secrets:
  - fact_name: "root_hash"
    vault_path: "{{ vault_kv_path }}/servers/{{ inventory_hostname_short }}/hashes"
    value_name: "root_{{ default_hash_type }}"
{%endraw%}
```

Create the tasks that load the OpenBao secrets:

```console
$ cat tasks/load_vault.yml
```

```yaml
{%raw%}
- name: Log in to OpenBao (userpass)
  ansible.builtin.uri:
    url: "{{ openbao_url }}/v1/auth/userpass/login/{{ openbao_username }}"
    method: POST
    body:
      password: "{{ openbao_password }}"
    body_format: json
    return_content: true
    timeout: 60
  register: login_output
  until: login_output is succeeded
  retries: 3
  delay: 5
  delegate_to: 127.0.0.1
  no_log: true

- name: Load secrets
  ansible.builtin.uri:
    url: "{{ openbao_url }}/v1/{{ item.vault_path }}"
    method: GET
    headers:
      X-Vault-Request: "true"
      X-Vault-Token: "{{ login_output.json.auth.client_token }}"
    return_content: true
    timeout: 60
  register: apicall_output
  until: apicall_output is succeeded
  retries: 3
  delay: 5
  delegate_to: 127.0.0.1
  loop: "{{ vault_secrets }}"
  no_log: true

- name: Set fact for any secret
  ansible.builtin.set_fact:
    "{{ item.item.fact_name }}": "{{ item.json.data.data[item.item.value_name] }}"
  loop: "{{ apicall_output.results }}"
  loop_control:
    label: "{{ item.item.fact_name }}"
  no_log: true
{%endraw%}
```


**Step 3: Password Deployment**

The retrieved hash is applied as-is, which is equivalent to `chpasswd -e` (encrypted mode):

```bash
echo 'root:$y$j9T$...' | chpasswd -e
```

Create the playbook tasks that check and update the password hash. The `ansible.builtin.user` module writes the pre-computed hash to `/etc/shadow`, and the assertion stops the play if the hash is missing or does not look like a SHA-512 (`$6$`) or yescrypt (`$y$`) hash:

```console
$ cat tasks/update_root_password.yml
```

```yaml
{%raw%}
- name: Check that the root hash is valid
  ansible.builtin.assert:
    that:
      - root_hash is defined
      - root_hash is match('^[$](6|y)[$]')
    fail_msg: "Missing or invalid root hash for {{ inventory_hostname_short }}"
    quiet: true
  no_log: true

- name: Update root password hash
  ansible.builtin.user:
    name: root
    password: "{{ root_hash }}"
  no_log: true
{%endraw%}
```

## Security Considerations

1. **Password Complexity**: 24 characters drawn from a 67-symbol set provide ~145 bits of entropy
2. **Salt Randomization**: Each hash uses a unique random salt (generated by `openssl` / `mkpasswd`)
3. **Old Password Retention**: The previous password is kept as `root_old_password` for rollback; older ones remain available in the KV v2 version history
4. **Hashes Only**: Passwords are never deployed in plaintext; only pre-hashed values are sent to target systems
5. **Credential Delegation**: All OpenBao API calls are delegated to localhost, keeping tokens off managed nodes
6. **No Secrets in Logs**: Tasks handling the token or the hashes use `no_log: true`

## Operational Workflow

1. Security team runs rotation script for target hosts
2. Script generates new passwords and updates OpenBao KV store
3. Infrastructure team deploys changes via Ansible playbook
4. Ansible retrieves OS-appropriate hashes and updates `/etc/shadow`
5. Old passwords remain accessible in OpenBao for emergency access

**Caveat:** OpenBao is updated before Ansible deploys the new hashes. Until the deployment has run, the password actually set on a host is `root_old_password`. Running the script twice for the same host before deploying overwrites that value, and the real password can then only be recovered from the KV v2 version history.

## Benefits

- **Automated Rotation**: Eliminates manual password management
- **OS Awareness**: Automatically selects compatible hash algorithms
- **Audit Trail**: All password changes tracked in OpenBao (with an audit device enabled)
- **Zero-Downtime**: Password rotation occurs without service interruption
- **Separation of Duties**: Password generation and deployment are separate operations
