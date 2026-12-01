---
layout: post
title: "Monitoring Proxmox Mail Gateway Queue with Prometheus"
date: 2025-03-19 18:52:00 +0000
categories: [monitoring, automation]
tags: [proxmox mail gateway, prometheus, grafana]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "Monitoring the Proxmox Mail Gateway queue with Prometheus"
---


## Overview

Proxmox Mail Gateway (PMG) relies on Postfix to relay mail, so a growing Postfix queue is often the first sign of a delivery problem; exposing queue sizes to Prometheus lets you alert on it before users notice.

The monitoring solution consists of three components:
- A shell script that extracts Postfix queue metrics
- Prometheus Node Exporter for metric collection
- A cron job for automated metric generation

## Implementation

### Queue Monitoring Script

Save the following script as `/usr/local/bin/postfix-queue-metrics.sh` and make it executable (`chmod 755`). It generates Prometheus-compatible metrics for all Postfix queue instances:

```bash
{%raw%}
#!/bin/sh
# Based on https://github.com/anarcat/puppet-mtail/blob/master/files/postfix-queues-sizes
test -x /usr/sbin/postmulti || exit 0

queues="active bounce corrupt deferred flush hold incoming maildrop"
instances=$(/usr/sbin/postmulti -l | awk '{print $1}')

cat << EOF
# HELP postfix_queue_length Postfix mail queue.
# TYPE postfix_queue_length gauge
EOF

for instance in ${instances}; do
    if [ "x${instance}" = "x-" ]; then
        instance=postfix
    fi
    spool_dir=/var/spool/${instance}
    for queue in ${queues}; do
        test -d ${spool_dir}/${queue} || continue
        printf 'postfix_queue_length{postfix_instance="%s",queue="%s"} ' $instance $queue
        find "${spool_dir}/${queue}" -type f -print | wc -l
    done
done
exit 0
{%endraw%}
```

The script assumes the queues live under `/var/spool/<instance>`. If your instances use another queue directory, you can query it with `postmulti -i "$instance" -x postconf -h queue_directory`.

### Queue Types Monitored

- **active**: Messages currently being delivered
- **bounce**: Per-recipient delivery status records, used to build bounce (non-delivery) notifications
- **corrupt**: Messages with formatting issues
- **deferred**: Messages scheduled for retry
- **flush**: Fast-flush logs, one per destination, listing deferred messages to deliver on request (e.g. ETRN)
- **hold**: Administrative hold queue
- **incoming**: Newly received messages
- **maildrop**: Messages from local submission

### Add a cron job

Create the file `/etc/cron.d/postfix-queue-metrics` to run the script continuously:

```text
*/5 * * * * root /usr/local/bin/postfix-queue-metrics.sh > /var/lib/prometheus/node-exporter/postfix.prom.tmp && mv /var/lib/prometheus/node-exporter/postfix.prom.tmp /var/lib/prometheus/node-exporter/postfix.prom
```

This executes the script every five minutes, writing metrics to the Node Exporter textfile directory (the one passed to `--collector.textfile.directory`; `/var/lib/prometheus/node-exporter` is the Debian default). Writing to a temporary file and renaming it makes the update atomic, so Node Exporter never reads a half-written file.


## Prometheus Configuration

Add the PMG target to your Prometheus configuration:

```yaml
scrape_configs:
  - job_name: 'pmg-mail-gateway'
    static_configs:
      - targets: ['pmg.example.com:9100']
    scrape_interval: 30s
```

## Alerting Rules

Implement proactive monitoring with these Prometheus alerting rules:

```yaml
{%raw%}
groups:
  - name: postfix_queues
    rules:
      - alert: PostfixQueueHigh
        expr: postfix_queue_length > 100
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High Postfix queue length on {{ $labels.instance }}"
          description: "Queue {{ $labels.queue }} has {{ $value }} messages"
      
      - alert: PostfixDeferredQueueCritical
        expr: postfix_queue_length{queue="deferred"} > 500
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "Critical deferred queue length"
          description: "Deferred queue has {{ $value }} messages, indicating delivery issues"
{%endraw%}
```


## Grafana Visualization

Create comprehensive dashboards using these PromQL queries:

```promql
# Total queue length across all instances
sum(postfix_queue_length) by (queue)

# Queue growth rate (deriv() for a gauge; rate() is only for counters)
deriv(postfix_queue_length[15m])

# Instance-specific queue distribution
postfix_queue_length{postfix_instance="postfix"}
```

