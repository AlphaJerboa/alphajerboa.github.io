---
layout: page
title: Projects
permalink: /projects/
---

The kind of infrastructure I design and build. Each block describes a pattern I have designed and deployed, with the articles that go into the details. Contexts are deliberately generic: no customer or employer specifics.

<div class="project">
<h2>Secrets & PKI as the backbone</h2>
<p><strong>Problem —</strong> secrets scattered in config files, CI variables and wikis; certificates renewed by hand.<br>
<strong>Approach —</strong> OpenBao as the single source of truth: PKI hierarchy (HSM-backed root), AppRoles for automation, secrets consumed by Ansible and by agents next to the applications, automated certificate distribution and password rotation, bootstrap secrets encrypted with sops/age.</p>
<p class="stack">OpenBao · HSM · Ansible · sops/age · Vault Agent · ACME</p>
<ul>
  <li><a href="{{ '/cloud/2026/03/30/secret-management-for-it-engineer.html' | relative_url }}">Secret management for IT engineers</a></li>
  <li><a href="{{ '/security/automation/2024/10/03/integrating-ansible-vault-w-openbao.html' | relative_url }}">Integrating Ansible Vault with OpenBao</a></li>
  <li><a href="{{ '/security/automation/2024/10/09/certificate-management-openbao-ansible.html' | relative_url }}">Storing certificates in OpenBao and deploying them with Ansible</a></li>
  <li><a href="{{ '/security/automation/2025/11/07/automated-root-password-rotation-openbao-ansible.html' | relative_url }}">Automated root password rotation</a></li>
  <li><a href="{{ '/cloud/automation/2026/04/23/semaphore-and-vault-agent.html' | relative_url }}">Securing Semaphore UI with Vault Agent</a></li>
</ul>
</div>

<div class="project">
<h2>Least-privilege ACME with DNS-01</h2>
<p><strong>Problem —</strong> DNS-01 usually relies on a credential that can rewrite the whole zone.<br>
<strong>Approach —</strong> one TSIG key per host on an authoritative Knot DNS server, restricted to TXT records at that host's own <code>_acme-challenge</code> names; keys generated and stored in OpenBao, ACLs checked with positive and negative update tests.</p>
<p class="stack">Knot DNS · TSIG · certbot · RFC 2136 · OpenBao</p>
<ul>
  <li><a href="{{ '/security/automation/2026/11/30/acme-dns01-knot-tsig-per-host.html' | relative_url }}">ACME DNS-01 with Knot DNS: one TSIG key per host</a></li>
</ul>
</div>

<div class="project">
<h2>Hardened Linux baseline</h2>
<p><strong>Problem —</strong> servers built by hand drift apart and are hard to audit.<br>
<strong>Approach —</strong> hardened golden images built with Packer (custom partitioning, CIS-aligned settings), a hardening baseline applied as code, automatic security updates, host-based detection and compliance metrics exposed to the monitoring stack.</p>
<p class="stack">Packer · Ansible · CIS benchmarks · auditd · Wazuh · Prometheus</p>
<ul>
  <li><a href="{{ '/security/automation/cloud/2025/12/01/custom-outscale-omi-for-hardening.html' | relative_url }}">Building a hardened Debian image with custom partitioning</a></li>
  <li><a href="{{ '/security/automation/2024/08/01/unattended-upgrades-on-debian-servers.html' | relative_url }}">Unattended upgrades on Debian servers</a></li>
  <li><a href="{{ '/container/security/2024/09/07/journald_for_docker_and_wazuh.html' | relative_url }}">Container logs in Wazuh with journald</a></li>
  <li><a href="{{ '/security/monitoring/prometheus/2025/09/04/security-compliance-monitoring-with-prometheus.html' | relative_url }}">Security compliance monitoring with Prometheus</a></li>
</ul>
</div>

<div class="project">
<h2>Mesh networking across providers</h2>
<p><strong>Problem —</strong> a central VPN concentrator is a bottleneck and ties the infrastructure to a single hosting provider.<br>
<strong>Approach —</strong> a self-hosted Headscale control plane, every server and user device enrolled in a Tailscale mesh with tag-based ACLs, private networks reached through redundant subnet routers, enrollment automated with OpenTofu and cloud-init.</p>
<p class="stack">Headscale · Tailscale · OpenTofu · cloud-init · ACLs</p>
<ul>
  <li><a href="{{ '/networking/security/2026/08/25/headscale-tailscale-retex-production.html' | relative_url }}">Headscale/Tailscale in production: lessons learned</a></li>
</ul>
</div>

<div class="project">
<h2>Single sign-on, including legacy apps</h2>
<p><strong>Problem —</strong> applications with their own user databases, some without any SSO support.<br>
<strong>Approach —</strong> Keycloak as identity provider (OIDC), native integration where possible, an authenticating reverse proxy in front of legacy applications.</p>
<p class="stack">Keycloak · OIDC · OAuth2 Proxy · Nginx</p>
<ul>
  <li><a href="{{ '/security/2026/04/22/sso-for-legacy-app.html' | relative_url }}">SSO for legacy applications</a></li>
</ul>
</div>
