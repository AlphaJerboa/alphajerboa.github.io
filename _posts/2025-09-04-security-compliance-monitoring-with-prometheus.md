---
layout: post
title: "Implementing Prometheus Security Compliance Monitoring for CrowdStrike Falcon Agents"
date: 2025-09-04 17:00:00 +0000
categories: [security, monitoring, prometheus]
tags: [prometheus, crowdstrike, falcon, compliance, alerting]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "Compliance monitoring using Prometheus."
---

## Introduction

This post demonstrates how to configure Prometheus to automatically detect servers missing CrowdStrike Falcon endpoint protection agents.

The queries rely on node_exporter's systemd collector, which is disabled by default: start node_exporter with `--collector.systemd`.

## Implementation

### PromQL Query

The core compliance check uses the following PromQL expression:

```promql
group by (instance) (
  up{job="servers"}==1 
  unless on(instance) 
  node_systemd_unit_state{name="falcon-sensor.service", state="active"} == 1
)
```

**Query breakdown:**
- `up{job="servers"}==1`: Identifies all actively monitored servers
- `node_systemd_unit_state{name="falcon-sensor.service", state="active"} == 1`: Selects instances where the Falcon sensor service is active (the metric exposes one series per state with a value of 0 or 1, so the `== 1` filter is required; without it, a stopped sensor still has an `active` series with value 0 and would be excluded from the alert)
- `unless on(instance)`: Excludes instances that match the condition
- `group by (instance)`: Organizes results by host instance

### Alerting Rule Configuration

Add this to a rule file referenced by `rule_files` in `prometheus.yml`:

```yaml
{%raw%}
groups:
  - name: security_compliance
    rules:
      - alert: CrowdStrikeFalconAgentDown
        expr: |
          group by (instance) (
            up{job="servers"}==1 
            unless on(instance) 
            node_systemd_unit_state{name="falcon-sensor.service", state="active"} == 1
          )
        for: 5m
        labels:
          severity: critical
          compliance: security
          service: crowdstrike-falcon
        annotations:
          summary: "CrowdStrike Falcon agent not running on {{ $labels.instance }}"
          description: |
            The CrowdStrike Falcon endpoint protection agent is not active on 
            {{ $labels.instance }}. This requires immediate attention.
          remediation: "Verify falcon-sensor.service status and restart if necessary"
{%endraw%}
```


### Advanced Patterns

**Multi-environment support:**
```promql
{%raw%}
group by (instance, environment) (
  up{job="servers", environment=~"production|staging"}==1 
  unless on(instance) 
  node_systemd_unit_state{name="falcon-sensor.service", state="active"} == 1
)
{%endraw%}
```

**Grace period after boot:**

This variant suppresses the alert during the first hour after every boot (not only for newly provisioned systems), giving the sensor time to start:

```promql
{%raw%}
group by (instance) (
  up{job="servers"}==1 
  unless on(instance) 
  node_systemd_unit_state{name="falcon-sensor.service", state="active"} == 1
) 
and on(instance) 
(time() - node_boot_time_seconds) > 3600
{%endraw%}
```

**Handle exceptions:**
```promql
{%raw%}
group by (instance) (
  up{job="servers", falcon_required!="false"}==1 
  unless on(instance) 
  node_systemd_unit_state{name="falcon-sensor.service", state="active"} == 1
)
{%endraw%}
```

### Compliance Metrics

Monitor overall compliance status:

```promql
{%raw%}
# Total managed servers
count(up{job="servers"}==1)

# Servers with active Falcon agents
count(node_systemd_unit_state{name="falcon-sensor.service", state="active"} == 1)

# Compliance percentage
(count(node_systemd_unit_state{name="falcon-sensor.service", state="active"} == 1) / count(up{job="servers"}==1)) * 100
{%endraw%}
```
