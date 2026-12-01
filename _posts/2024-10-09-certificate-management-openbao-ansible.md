---
layout: post
title: "Storing Let's Encrypt Certificates in OpenBao vault and deploying them with Ansible"
date: 2024-10-09 16:59:00 +0000
categories: [security, automation]
tags: [letsencrypt, ansible, openbao]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "Certificate management with OpenBao and Ansible"
---


## Introduction

Managing SSL/TLS certificates across your infrastructure becomes seamless when you combine OpenBao's secure storage capabilities with Ansible's automation power.


## Setting Up OpenBao for Certificate Storage

### Storing DNS Registrar API Keys

First, we'll store the DNS registrar API key in OpenBao, which will be used for the DNS challenge during Let's Encrypt certificate generation:

```bash
{%raw%}
# Store the DNS registrar API key in OpenBao (value read from stdin, end with Ctrl+D)
bao kv put -mount=kv cloud/dnsregistrar api_key=-
{%endraw%}
```

Reading the value from stdin (`api_key=-`) or from a file (`api_key=@file`) keeps the key out of your shell history and the process list.

### Retrieving API Keys for Certificate Generation

When generating Let's Encrypt certificates using DNS challenge, retrieve the API key from OpenBao:

```bash
{%raw%}
# Retrieve the DNS registrar API key
API_KEY=$(bao kv get -format json -mount kv cloud/dnsregistrar | jq -r '.data.data.api_key')
{%endraw%}
```

This approach ensures that sensitive API credentials are never hardcoded in your automation scripts or stored in plain text files.

### Storing Certificates in OpenBao

Once the Let's Encrypt certificate is generated using the DNS challenge, store both the certificate and private key in OpenBao encoded in base64. The data is sent as JSON on stdin, so the private key never appears on a command line:

```bash
{%raw%}
# Store certificate and private key in OpenBao (base64 encoded, same as base64 -w0)
jq -n --rawfile pub "$CRT_FILE" --rawfile key "$KEY_FILE" \
    '{public_key: ($pub | @base64), private_key: ($key | @base64)}' \
  | bao kv put -mount=kv "services/$DOMAIN" -
{%endraw%}
```

Where:
- `$DOMAIN` is the domain name for the certificate
- `$CRT_FILE` is the path to the certificate file
- `$KEY_FILE` is the path to the private key file

Despite its name, the `public_key` field holds the certificate itself (PEM, base64-encoded); the field names are kept consistent with the renewal script linked below.

The base64 encoding stores the certificate data as a single line of text, which avoids formatting issues with multiline PEM data when passing values around. It is optional: you can also store the raw PEM with `public_key=@cert.pem`, in which case drop the `b64decode` filter in the Ansible tasks below.

## Renewing certificates stored in OpenBao

Use a script to check existing certificates and renew them. [Here](https://github.com/AlphaJerboa/secure-infra-toolkit/blob/main/scripts/lego-certificates-to-openbao.sh) is a complete example: it uses the [lego](https://github.com/go-acme/lego) ACME client with any of its DNS providers, and keeps the ACME account, the DNS provider credentials and the certificates in OpenBao.

## Configuring Ansible for Certificate Deployment

### Variable Definition

Define the OpenBao paths and secrets to retrieve in your Ansible variables:

```yaml
{%raw%}
# Ansible variables for OpenBao integration
vault_kv_path: "kv/data"

vault_secrets:
  - fact_name: "svc_cert_pub"
    vault_path: "{{ vault_kv_path }}/services/{{ service_fqdn.split(',')[0] }}"
    value_name: "public_key"
  - fact_name: "svc_cert_key"
    vault_path: "{{ vault_kv_path }}/services/{{ service_fqdn.split(',')[0] }}"
    value_name: "private_key"
{%endraw%}
```

This configuration:
- Uses `vault_kv_path` to define the base path for the KV v2 mount (`kv/data`)
- Extracts the primary domain from `service_fqdn` using `split(',')[0]` to handle multi-domain certificates
- Maps OpenBao secret values to Ansible facts (`svc_cert_pub` and `svc_cert_key`)
- Dynamically constructs the vault path based on the service domain

### Ansible Tasks for Certificate Retrieval

The following Ansible tasks authenticate with OpenBao and retrieve the stored certificates:

```yaml
{%raw%}
- name: Authenticate to OpenBao
  ansible.builtin.uri:
    url: '{{ openbao_url }}/v1/auth/userpass/login/{{ openbao_username }}'
    method: 'POST'
    body: '{"password": "{{ openbao_password }}"}'
    body_format: json
    return_content: yes
    timeout: 60
  register: login_output
  until: login_output is succeeded
  retries: 3
  delay: 5
  delegate_to: 127.0.0.1
  run_once: true
  no_log: true

- name: Load secrets
  ansible.builtin.uri:
    url: '{{ openbao_url }}/v1/{{ item.vault_path }}'
    method: 'GET'
    headers:
      X-Vault-Request: true
      X-Vault-Token: '{{ login_output.json.auth.client_token }}'
    body_format: json
    return_content: yes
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
  loop: '{{ apicall_output.results }}'
  loop_control:
    label: "{{ item.item.fact_name }}"
  no_log: true
{%endraw%}
```

This task sequence:
1. **Authentication**: Authenticates with OpenBao using the userpass authentication method, once per play (`run_once`), retrying on failure
2. **Secret retrieval**: Loops through the `vault_secrets` list to retrieve each certificate component
3. **Fact setting**: Creates Ansible facts (`svc_cert_pub` and `svc_cert_key`) containing the base64-encoded certificate data

`no_log: true` keeps the token and the secrets out of the Ansible output and logs. Never print the token with a debug task.

As an alternative to raw API calls, the `community.hashi_vault` collection provides a lookup plugin that can read KV secrets; check its documentation for OpenBao compatibility with your version.

### Certificate Deployment Tasks

Once the certificate data is retrieved and stored in Ansible facts, deploy them to the target servers:

```yaml
{%raw%}
- name: Create public certificate
  ansible.builtin.copy:
    content: '{{ svc_cert_pub | b64decode }}'
    dest: "{{ web_cert_folder }}/{{ service_fqdn.split(',')[0] }}.crt"
    owner: root
    group: root
    mode: "0644"
  when: svc_cert_pub | default('') | length > 0

- name: Create private key
  ansible.builtin.copy:
    content: '{{ svc_cert_key | b64decode }}'
    dest: "{{ web_cert_folder }}/{{ service_fqdn.split(',')[0] }}.key"
    owner: root
    group: "{{ web_group }}"
    mode: "0640"
  when: svc_cert_key | default('') | length > 0
  no_log: true
{%endraw%}
```

These deployment tasks:
- **Decode base64 data**: Use the `b64decode` filter to convert the stored base64 certificate data back to PEM format
- **Create certificate files**: Write the decoded certificate and key to the specified directory using the primary service FQDN as the filename
- **Set secure permissions**: The certificate is public (`0644`); the private key is owned by root with the web server group (`web_group`) and mode `0640`, so the web server can read it but other users cannot
- **Conditional execution**: Only create files when the corresponding certificate data exists in the facts (the explicit `length > 0` test is required by ansible-core 2.19+, which no longer accepts non-boolean strings as conditionals)

