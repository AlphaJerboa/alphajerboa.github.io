---
layout: page
title: About
permalink: /about/
---

<img class="about-avatar" src="{{ '/assets/avatar.jpeg' | relative_url }}" alt="alphajerboa avatar">

I am an infrastructure and security engineer with more than twenty years of hands-on experience, from large-scale Linux operations to the design of secure, automated infrastructure.

## What I do

- **Secure-by-design infrastructure** — network segmentation and filtering, bastions, mesh networking, high availability.
- **Identity and secrets** — SSO (Keycloak, OIDC), PKI and secrets management (OpenBao, HSM, sops/age).
- **Hardening and detection** — CIS-aligned baselines, hardened images, host-based detection (Wazuh), compliance monitoring.
- **Everything as code** — Ansible, OpenTofu, Packer, CI pipelines, and documentation as code (AsciiDoc).

## How I work

- **Least privilege by default**: every credential should be able to do one thing only.
- **Automate, test, document**: if it is not in Git, it does not exist; if it is not tested, it does not work.
- **Pragmatic**: from architecture choices in small and mid-sized organisations down to the last configuration line.

## Background

I started in software development, spent a decade operating large Linux/Unix fleets, then moved to enterprise networking (routing, load balancers, firewalls, SD-WAN) and security. Today I combine the three: designing and building infrastructure where security is part of the architecture, not an afterthought. Offensive security training taught me to look at my own designs the way an attacker would.

## About this blog

Field notes from real deployments, written to be reusable. Examples use documentation domains and addresses (`example.com`, `192.0.2.0/24`); they never describe a specific organisation. Opinions are my own.

Content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code and articles: [github.com/AlphaJerboa](https://github.com/AlphaJerboa).
