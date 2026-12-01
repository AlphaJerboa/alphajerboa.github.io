---
layout: post
title: "Integrating Ansible Vault with OpenBao"
date: 2024-10-03 07:59:00 +0000
categories: [security, automation]
tags: [ansible, openbao]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "How to store the Ansible Vault password in OpenBao"
---

## Overview

This guide demonstrates how to store the Ansible Vault password in OpenBao and retrieve it dynamically during playbook execution, eliminating the need to store sensitive vault passwords in plaintext files.

## Prerequisites

- OpenBao server running and accessible
- OpenBao CLI (`bao`) installed
- Valid OpenBao authentication token
- Ansible installed
- KV secrets engine enabled in OpenBao

## Architecture

The solution uses a shell script as a vault password file that queries OpenBao at runtime to retrieve the Ansible Vault passphrase. This approach provides:

- Centralized secret management
- Audit logging through OpenBao
- Token-based authentication
- No plaintext passwords on disk (the short-lived OpenBao token is the only credential on disk; keep its TTL short)

## Implementation

### 1. Configure OpenBao Policy

Create a policy file `ansible-vault-reader.hcl` with read permissions for the Ansible vault password:

```hcl
path "kv/data/iac/ansible" {
  capabilities = ["read"]
}
```

Apply the policy to OpenBao:

```bash
bao policy write ansible-vault-reader ansible-vault-reader.hcl
```

Attach this policy to your user or token:

```bash
# For userpass authentication
bao write auth/userpass/users/your-username/policies token_policies="ansible-vault-reader"

# Or create a token with this policy
bao token create -policy="ansible-vault-reader"
```

### 2. Store the Vault Password in OpenBao

First, store your Ansible Vault password in OpenBao's KV secrets engine. Avoid putting the secret on the command line (it would end up in your shell history and in the process list); with `-` the value is read from stdin:

```bash
bao kv put -mount=kv iac/ansible vault_passphrase=-
```

Type the passphrase, then press `Ctrl+D`. Alternatively, `vault_passphrase=@file` reads the value from a file.

### 3. Create the Password Retrieval Script

Create `bao-password.sh` with the following content:

```bash
#!/usr/bin/env bash
set -euo pipefail

export BAO_ADDR="${BAO_ADDR:-https://vault.example.com}"

if ! bao token lookup >/dev/null 2>&1; then
  echo "No token to reach OpenBao, log in to your OpenBao instance before running this script" >&2
  exit 1
fi

exec bao kv get -mount=kv -field=vault_passphrase iac/ansible
```

Make the script executable:

```bash
chmod +x bao-password.sh
```

### 4. Script Breakdown

- **`set -euo pipefail`**: Ensures the script fails on errors, unset variables, and failures inside pipelines
- **`BAO_ADDR`**: Points the OpenBao CLI to your server, keeping any value already set in the environment
- **Token validation**: Checks if a valid OpenBao token exists before proceeding, and prints errors to stderr so they never get mistaken for the passphrase
- **Secret retrieval**: Fetches only the `vault_passphrase` field with `-field`, no `jq` needed

### 5. Run Ansible Playbooks

Execute your playbooks using the script as the vault password file:

```bash
ansible-playbook -i inventory/ --vault-password-file=./bao-password.sh main.yml
```

## Authentication

Before running playbooks, ensure you're authenticated to OpenBao:

```bash
bao login -method=userpass username=your-username
# or, for a token (prompted interactively, so it stays out of your shell history)
bao login
```

The script validates the token before attempting to retrieve secrets, providing clear error messages if authentication is missing.

## Security Considerations

- **Token Storage**: After `bao login`, the token is stored by the token helper in a file in your home directory (`~/.vault-token` by default for Vault-compatible clients; check the documentation for your version). It is the only credential on disk, so keep its TTL short
- **Script Permissions**: Ensure the password script has appropriate file permissions (700 or 750)
- **Token Lifecycle**: Use token renewal mechanisms for long-running automation
- **Audit Logging**: All secret access is logged by OpenBao for compliance and security audits
- **Network Security**: Use HTTPS for all OpenBao communications

## Advantages

1. **No Plaintext Passwords**: Vault passwords never stored on disk in plaintext (the short-lived token is the only credential on disk; keep its TTL short)
2. **Centralized Management**: Single source of truth for vault passwords
3. **Access Control**: Leverage OpenBao's RBAC for fine-grained permissions
4. **Rotation**: Update the passphrase in one place after rekeying with `ansible-vault rekey`
5. **Audit Trail**: Complete audit log of when vault passwords were accessed

## Troubleshooting

**Error: "No token to reach vault"**
- Run `bao login` to authenticate
- Verify your OpenBao token hasn't expired

**Error: Permission denied**
- Ensure your token has read permissions on the `kv/iac/ansible` path
- Check OpenBao policies assigned to your token

**Error: Connection refused**
- Verify `BAO_ADDR` is correct
- Ensure network connectivity to OpenBao server
- Check firewall rules

## Conclusion

This integration provides a secure, auditable method for managing Ansible Vault passwords through OpenBao, following infrastructure-as-code and secret management best practices.
