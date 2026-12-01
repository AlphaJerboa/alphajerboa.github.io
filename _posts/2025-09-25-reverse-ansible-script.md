---
layout: post
title: "Reverse Ansible: When the Target Pulls Its Own Configuration"
date: 2025-09-25 15:10:00 +0000
categories: [automation, gitops]
tags: [ansible, git, github, bash]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "GitOps-style workstation management with a single command!"
---

Most Ansible setups follow the traditional push model - a control node connects to target servers and applies configurations. But what if we flip this around?

Here's an interesting pattern where the target machine pulls and applies its own Ansible playbook from a remote Git repository:

```bash
{%raw%}
#!/usr/bin/env bash
#
# Bootstrap a workstation: install Ansible, fetch a (private) playbook repository
# and run it against the local machine ("reverse Ansible": the target pulls its
# own configuration).
#
# The access token is never written to disk, to the script or to the git remote:
# it comes from GIT_TOKEN or is prompted, and is passed to git as an HTTP header
# through environment variables (not visible in the process list).
#
# Environment:
#   REPO_URL     repository, without scheme (required), e.g. github.com/you/workstation-ansible.git
#   REPO_BRANCH  branch to use               (default: main)
#   PLAYBOOK     playbook to run             (default: main.yml)
#   GIT_TOKEN    token for a private repository (prompted if unset; empty = public repository)
#
# Usage:
#   REPO_URL=github.com/you/workstation-ansible.git ./ansible-local-bootstrap.sh [tag]
#   curl -fsSL https://raw.githubusercontent.com/AlphaJerboa/secure-infra-toolkit/main/scripts/ansible-local-bootstrap.sh \
#     | REPO_URL=github.com/you/workstation-ansible.git bash -s -- development

set -euo pipefail

: "${REPO_URL:?REPO_URL must be set, e.g. github.com/you/workstation-ansible.git}"
REPO_BRANCH="${REPO_BRANCH:-main}"
PLAYBOOK="${PLAYBOOK:-main.yml}"
TAGS="common,${1:-setup}"

die() { echo "[ERROR] $*" >&2; exit 1; }

WORK_DIR=$(mktemp -d)
trap 'rm -rf "$WORK_DIR"' EXIT

echo "Installing git and Ansible (sudo password may be requested)..."
sudo apt-get update -qq
sudo apt-get install -y -qq git ansible-core

if [[ -z "${GIT_TOKEN+set}" && -r /dev/tty ]]; then
  # stdin may be the script itself (curl | bash): read from the terminal.
  read -rsp "Git token (leave empty for a public repository): " GIT_TOKEN < /dev/tty
  echo
fi

clone_args=(clone --quiet --depth=1 --branch "$REPO_BRANCH" "https://$REPO_URL" "$WORK_DIR/repo")
if [[ -n "${GIT_TOKEN:-}" ]]; then
  auth=$(printf 'x-access-token:%s' "$GIT_TOKEN" | base64 -w0)
  GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=http.extraHeader \
  GIT_CONFIG_VALUE_0="Authorization: Basic $auth" \
    git "${clone_args[@]}" || die "unable to clone $REPO_URL"
  unset auth GIT_TOKEN
else
  git "${clone_args[@]}" || die "unable to clone $REPO_URL"
fi

cd "$WORK_DIR/repo"
ansible-playbook --connection=local --inventory localhost, \
  --tags "$TAGS" --ask-become-pass "$PLAYBOOK"
{%endraw%}
```

Note: `--connection=local` makes Ansible run against localhost without SSH.

The `common` tag always runs; the optional argument adds one more tag (default: `setup`).

The script installs `ansible-core` only, without the community collections: install any collections your playbook needs via a `requirements.yml` file (`ansible-galaxy collection install -r requirements.yml`).

## Why This Pattern Works

This approach turns the traditional Ansible model on its head:

- **No control node needed** - each target manages itself
- **Git as the source of truth** - configurations are versioned and centrally stored
- **Self-bootstrapping** - the script installs its own dependencies (git, ansible-core)
- **Flexible targeting** - uses tags to run specific parts of the playbook
- **Security-conscious** - supports private repositories with credentials

## Perfect For

- Workstation setup scripts
- Cloud instance bootstrapping
- Self-configuring containers
- GitOps-style infrastructure management

Sometimes it's easier to teach a server to configure itself than to configure it remotely. 


## Real-World Usage Example

Here's how to set this up for Linux workstation configuration:

### 1. Create Your Private Ansible Repository

First, create a private GitHub repository (e.g., `my-workstation-ansible`) with your Ansible playbooks:

```
my-workstation-ansible/
├── main.yml
├── roles/
│   ├── common/
│   ├── development/
│   └── multimedia/
└── group_vars/
    └── all.yml
```

### 2. Get the Bootstrap Script

The script is generic: it is configured through environment variables, and the access token of your private repository is **never stored** — neither in the script, nor in the git remote, nor on disk. It is read from `GIT_TOKEN` or prompted at runtime, then passed to git as an HTTP header.

Source: [ansible-local-bootstrap.sh](https://github.com/AlphaJerboa/secure-infra-toolkit/blob/main/scripts/ansible-local-bootstrap.sh)

Use a fine-grained token, read-only, limited to the playbook repository, with an expiration date.

### 3. One-Line Workstation Setup

On any fresh Debian/Ubuntu workstation, run:
```bash
curl -fsSL https://raw.githubusercontent.com/AlphaJerboa/secure-infra-toolkit/main/scripts/ansible-local-bootstrap.sh \
  | REPO_URL=github.com/yourusername/my-workstation-ansible.git bash
```

Or with a specific tag:
```bash
curl -fsSL https://raw.githubusercontent.com/AlphaJerboa/secure-infra-toolkit/main/scripts/ansible-local-bootstrap.sh \
  | REPO_URL=github.com/yourusername/my-workstation-ansible.git bash -s -- development
```

As with any `curl | bash`, read the script first, or pin it to a specific commit instead of `main`.

### 4. What Happens

1. Script installs git + ansible-core
2. Clones your private Ansible repository with a token that is never stored
3. Runs `ansible-playbook --connection=local` against localhost with the `common` tag plus the requested one (default: `setup`)
4. Cleans up temporary files

This gives you GitOps-style workstation management with a single command!
