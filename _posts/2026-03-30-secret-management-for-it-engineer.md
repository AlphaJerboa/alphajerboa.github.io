---
layout: post
title: "Secret Management for IT Engineers"
date: 2026-03-30 08:15:00 +0000
categories: [cloud]
tags: [kubernetes,openbao,opentofu,keycloak]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "Secret Management at Scale: Getting the IT Team Out of the Bottleneck"
---


> *A practical guide for IT engineers transitioning from manual secret handling to a self-service, auditable secret management platform — powered by OpenBao.*

---

## 1. The Problem

Growing engineering organizations hit the same wall. A common trajectory: apps get containerized, IaC becomes standard, and the CI/CD pipeline keeps expanding — but the secret management model doesn't evolve. Credentials end up in password manager exports, tokens are hardcoded in pipeline configs, and every new service or developer requires manual intervention from the IT team.

The next steps typically make it worse: Kubernetes, GitOps, and an internal developer platform where teams deploy their own DNS entries, certificates, OIDC connectors, and network configurations — autonomously.

The IT team becomes a bottleneck. The goal of this article is to explain how to get out of that position without sacrificing security.

---

## 2. Diagnosing the Symptoms

**Secrets in Git.** `.env` files, Terraform variable files, CI configs — leaked credentials in repositories have a wide blast radius and a permanent history.

**No audit trail.** Without centralized logging, incident response and compliance audits rely on guesswork. Who accessed what credential, and when, is simply unknown.

**Manual provisioning doesn't scale.** Each new CI job, developer, or service requires a human to generate and distribute credentials. This toil compounds as the organization grows.

**A password manager is not a platform.** Password managers work for individuals, not for programmatic access, secret rotation, or CI/CD integration. They are a stopgap.

**Inconsistent MFA.** Human access to sensitive credentials left to individual discipline rather than platform enforcement is a liability.

**The GitOps tension.** Everything-as-code breaks down at secrets. A deliberate integration model between the Git workflow and the secret store is required — workarounds don't hold.

---

## 3. Target Architecture

The destination has a few non-negotiable properties:

- **Single source of truth.** All secrets — credentials, tokens, certificates, OIDC configs — live in one centralized, access-controlled store.
- **Dynamic secrets.** Short-lived credentials generated on demand, scoped to what is needed, automatically revoked on expiry. No more long-lived tokens.
- **Self-service with policy guardrails.** Developers access their own secrets within defined policies, without opening a ticket. The IT team owns the policies, not the distribution.
- **Secrets never in Git.** GitOps manifests and IaC code reference secret paths. The secret store holds the values.
- **MFA enforced at the platform level.** Not a policy document — a technical enforcement on all human authentication paths.
- **Complete audit log.** Every read, write, renewal, and failed attempt is logged and shipped to a centralized platform.
- **Native Kubernetes integration.** Secrets injected into pods at runtime via a sidecar agent or CSI driver. Nothing sensitive in a manifest or ConfigMap.

---

## 4. Why OpenBao

In August 2023, HashiCorp relicensed Vault under the Business Source License (BSL), restricting use in competing products and introducing legal uncertainty for many organizations. **OpenBao** was forked from Vault, donated to the Linux Foundation, and released under MPL 2.0 — a genuinely open-source license with no commercial restrictions.

OpenBao is API-compatible with Vault. Existing tooling, Terraform providers, and Kubernetes integrations carry over. Key capabilities:

- **Auth methods**: OIDC, AppRole, Kubernetes ServiceAccount, LDAP — with MFA enforced at the IdP (OIDC)
- **Secret engines**: KV (v1/v2), PKI, database dynamic secrets, cloud provider credentials, SSH certificate signing
- **Policy engine**: HCL-based, explicit deny-by-default access control
- **Audit devices**: File, syslog, socket — full operation logging with context

For teams that require open governance over foundational infrastructure, OpenBao is the natural choice.

---

## 5. Key Integration Points

### 5.1 IaC Workflows
IaC tooling (Terraform, OpenTofu) authenticates to OpenBao via AppRole or OIDC. Provider credentials and sensitive inputs are retrieved dynamically at run time. No static credentials in variable files, CI environment variables, or state files.

### 5.2 CI/CD — Docker Registry Tokens
CI runners authenticate via OIDC tokens issued natively by the CI platform (GitLab, GitHub Actions, etc.). OpenBao validates the token and issues short-lived registry credentials (via a plugin or the registry's own robot accounts), scoped to the job and bounded by a TTL; the job revokes its lease at the end. No stored credentials in the pipeline.

### 5.3 Kubernetes & GitOps
Pods authenticate using their Kubernetes ServiceAccount token via the Kubernetes auth method. Secrets are delivered at runtime through the OpenBao Agent Injector (Vault-compatible) or the Secrets Store CSI Driver; alternatively, the External Secrets Operator syncs them into Kubernetes Secrets. Manifests and Helm charts contain no secret values. The GitOps repository — ArgoCD or Flux — references only secret paths. The repo stays clean.

### 5.4 Developer Self-Service
Each team gets a dedicated KV mount path. Policy templates grant scoped read/write access. Developers authenticate via OIDC with their existing SSO identity (for example from Keycloak), with MFA enforced at the IdP. No IT ticket required for standard secret operations.

### 5.5 Certificate Management
The PKI secrets engine acts as an internal CA. Short-lived TLS certificates are issued on demand and integrate with cert-manager in Kubernetes for automatic renewal. Full issuance logging included.

---

## 6. Security Foundations

- **Auto-unseal.** Use a cloud KMS or on-premises HSM for auto-unseal. Manual Shamir unseal is operationally impractical in production.
- **High availability.** Deploy OpenBao in HA mode with integrated Raft storage. A single-node instance is a single point of failure for all secret access.
- **Audit log pipeline.** Treat audit logs as security-critical. Ship them in real time to a SIEM. Logs stored only on the OpenBao node are not a reliable audit trail.
- **Secret zero.** Define a deliberate initialization ceremony: generate root credentials, bootstrap the platform, revoke the root token immediately.
- **Break-glass procedure.** Document and test emergency access paths — OIDC provider down, Raft quorum loss, KMS unavailable. These answers must exist outside the platform.
- **Least privilege.** All policies start from deny-all. Access is explicitly granted. Audit and revoke stale policies regularly.

---

## 7. Migration Sequence

A big-bang migration is unnecessary. The following order balances impact and risk:

1. **Deploy and harden OpenBao** — HA, auto-unseal, audit logging, log shipping.
2. **Migrate CI/CD secrets** — Replace hardcoded tokens with OIDC-based dynamic provisioning. Highest impact, lowest risk.
3. **Onboard IaC workflows** — Eliminate static provider credentials from pipelines and variable files.
4. **Roll out Kubernetes integration** — New workloads adopt native integration from day one; existing ones migrate progressively.
5. **Enable developer self-service** — Define namespace structure, deploy policy templates, enable OIDC login.
6. **Migrate shared secrets from password managers** — Move team credentials to the KV engine with ACLs and rotation. Manage the human change carefully.
7. **Enforce MFA universally** — Once adoption is stable, remove all remaining bypass paths.

---

## 8. Conclusion

Once Docker adoption, growing IaC usage, Kubernetes on the horizon, and increasing developer autonomy come together, the situation demands a secret management platform — not a collection of workarounds. OpenBao provides the technical foundation: dynamic secrets, policy-driven access, native k8s integration, and a complete audit trail, under a genuinely open-source license.

The IT team's role shifts from credential distributor to platform owner. Developers get autonomy within defined boundaries. Secrets stay out of Git. The bottleneck is gone.
