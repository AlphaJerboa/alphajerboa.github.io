---
layout: post
title: "Enabling Unattended Upgrades on Debian Servers"
date: 2024-08-01 17:55:00 +0000
categories: [security, automation]
tags: [ansible, prometheus, grafana]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "Turn on unattended upgrades on Debian systems"
---


Keeping Debian servers updated with security patches is critical for maintaining system security. This guide covers setting up automated security updates using `unattended-upgrades`, automating deployment with Ansible, and monitoring pending updates with Prometheus and Grafana.


## Ansible Automation

Automate the deployment across multiple servers using this playbook:

### Main Task (`tasks/main.yml`)

```yaml
{%raw%}
---
- name: Install unattended-upgrades packages
  ansible.builtin.apt:
    name:
    - unattended-upgrades
    state: present
  become: true

- name: Create required directory
  ansible.builtin.file:
    path: "/etc/systemd/system/apt-daily-upgrade.timer.d/"
    state: directory
    owner: root
    group: root
    mode: "0755"
  become: true

- name: Copy unattended configuration files
  ansible.builtin.copy:
    src: "{{ item.src }}"
    dest: "{{ item.dest }}"
    owner: root
    group: root
    mode: "0640"
  loop:
    - src: "files/50unattended-upgrades"
      dest: "/etc/apt/apt.conf.d/50unattended-upgrades"
    - src: "files/50apt-periodic"
      dest: "/etc/apt/apt.conf.d/50apt-periodic"
    - src: "files/apt-daily-upgrade.timer.override.conf"
      dest: "/etc/systemd/system/apt-daily-upgrade.timer.d/override.conf"
  become: true
  tags: install
  notify:
    - Reload systemd
{%endraw%}
```

### Handler (`handlers/main.yml`)

```yaml
---
- name: Reload systemd
  ansible.builtin.systemd_service:
    daemon_reload: true
  become: true
```

### Required Files

Create the required files:
```text
─── files/
    ├── 50apt-periodic
    ├── 50unattended-upgrades
    └── apt-daily-upgrade.timer.override.conf
```

The file files/apt-daily-upgrade.timer.override.conf can be used to override the default schedule:
```ini
[Timer]
OnCalendar=
OnCalendar=Mon *-*-* 06:00:00
```

Create the file files/50apt-periodic:
```text
# Increase verbosity to get activity details in journald
APT::Periodic::Verbose "2";
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Fine-tune the file 50unattended-upgrades, especially the section Unattended-Upgrade::Package-Blacklist in a production environment. Here is an extract:
```text
[...]
Unattended-Upgrade::Package-Blacklist {

    // Prevent docker containers restart
    // Note: docker-ce and friends come from download.docker.com, which is not
    // in the default Origins-Pattern, so these entries only matter if you
    // added that origin. docker.io is the Debian package.
    "docker-ce";
    "docker-ce-cli";
    "containerd.io";
    "docker-compose-plugin";
    "docker-buildx-plugin";
    "docker.io";

    // Only block these if you patch them manually within a defined SLA,
    // alerted by the rules below
    "dbus";
    "udev";

    // Prevent wazuh agent version mismatch with server
    "wazuh-agent";

};
[...]
```

A word of caution on the blacklist: do not block `openssh-server` or `systemd` from automatic security updates. Those are exactly the packages that receive critical fixes (for example regreSSHion, CVE-2024-6387, in OpenSSH). If you still decide to hold back a package, only do so if you patch it manually within a defined SLA, alerted by the rules below.

The Docker packages (`docker-ce`, `docker-ce-cli`, `containerd.io`, the plugins) come from `download.docker.com`, which is not part of the default `Unattended-Upgrade::Origins-Pattern`. Blacklisting them is therefore redundant unless you added that origin.

## Monitoring with Prometheus

The metrics used below are not exposed by node_exporter itself: they come from its textfile collectors `apt_info.py` (`apt_upgrades_pending`) and `reboot-required` (`node_reboot_required`), shipped in the Debian package `prometheus-node-exporter-collectors`.

### Prometheus Query

Monitor servers with pending updates:

```promql
apt_upgrades_pending > 0
```

### Prometheus Alerts

Add these alert rules to your Prometheus configuration to get notified about pending updates and reboot requirements:

```yaml
{%raw%}
groups:
  - name: debian_updates
    rules:
      - alert: PendingUpdates
        expr: apt_upgrades_pending > 0
        for: 24h
        labels:
          severity: warning
        annotations:
          summary: "Server {{ $labels.instance }} has pending updates"
          description: "{{ $labels.instance }} has {{ $value }} pending updates for more than 24 hours"

      - alert: RebootRequired
        expr: node_reboot_required > 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Server {{ $labels.instance }} requires reboot"
          description: "{{ $labels.instance }} requires a reboot to complete security updates"

      - alert: HighPendingUpdates
        expr: apt_upgrades_pending > 20
        for: 1h
        labels:
          severity: critical
        annotations:
          summary: "Server {{ $labels.instance }} has many pending updates"
          description: "{{ $labels.instance }} has {{ $value }} pending updates, immediate attention required"
{%endraw%}
```

`apt_upgrades_pending` counts all pending upgrades, not only security ones. To alert on security updates only, filter on the `origin` label (for example `apt_upgrades_pending{origin=~".*security.*"}`; check the label values exposed on your hosts).

### Grafana Dashboard

Import this dashboard configuration for a clean view of pending updates:

```json
{%raw%}
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": {
          "type": "grafana",
          "uid": "-- Grafana --"
        },
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "type": "dashboard"
      }
    ]
  },
  "editable": true,
  "fiscalYearStartMonth": 0,
  "graphTooltip": 0,
  "panels": [
    {
      "datasource": {
        "type": "prometheus",
        "uid": "YOUR_PROMETHEUS_UID"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "align": "auto",
            "cellOptions": {
              "type": "auto"
            },
            "filterable": true,
            "inspect": false
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              },
              {
                "color": "#EAB839",
                "value": 10
              },
              {
                "color": "red",
                "value": 20
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "instance"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Server"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "Value"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Pending Updates"
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 12,
        "w": 24,
        "x": 0,
        "y": 0
      },
      "id": 1,
      "options": {
        "cellHeight": "sm",
        "footer": {
          "countRows": true,
          "enablePagination": true,
          "fields": "",
          "reducer": ["sum"],
          "show": true
        },
        "showHeader": true,
        "sortBy": [
          {
            "desc": true,
            "displayName": "Pending Updates"
          }
        ]
      },
      "targets": [
        {
          "datasource": {
            "type": "prometheus",
            "uid": "YOUR_PROMETHEUS_UID"
          },
          "editorMode": "code",
          "exemplar": false,
          "expr": "apt_upgrades_pending > 0",
          "format": "table",
          "instant": true,
          "legendFormat": "__auto",
          "range": false,
          "refId": "A"
        }
      ],
      "title": "🔄 Servers with Pending Updates",
      "type": "table"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "YOUR_PROMETHEUS_UID"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "custom": {
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "vis": false
            }
          },
          "mappings": [],
          "unit": "short"
        }
      },
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 12
      },
      "id": 2,
      "options": {
        "displayLabels": [],
        "legend": {
          "displayMode": "table",
          "placement": "right",
          "values": ["value"]
        },
        "pieType": "pie",
        "reduceOptions": {
          "calcs": ["lastNotNull"],
          "fields": "",
          "values": false
        },
        "tooltip": {
          "mode": "single"
        }
      },
      "targets": [
        {
          "datasource": {
            "type": "prometheus",
            "uid": "YOUR_PROMETHEUS_UID"
          },
          "editorMode": "code",
          "expr": "sum by (instance) (apt_upgrades_pending)",
          "legendFormat": "{{instance}}",
          "range": true,
          "refId": "A"
        }
      ],
      "title": "📊 Update Distribution by Server",
      "type": "piechart"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "YOUR_PROMETHEUS_UID"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              },
              {
                "color": "#EAB839",
                "value": 5
              },
              {
                "color": "red",
                "value": 15
              }
            ]
          },
          "unit": "short"
        }
      },
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 12,
        "y": 12
      },
      "id": 3,
      "options": {
        "colorMode": "background",
        "graphMode": "area",
        "justifyMode": "center",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": ["lastNotNull"],
          "fields": "",
          "values": false
        },
        "textMode": "value_and_name",
        "wideLayout": true
      },
      "targets": [
        {
          "datasource": {
            "type": "prometheus",
            "uid": "YOUR_PROMETHEUS_UID"
          },
          "editorMode": "code",
          "expr": "sum(apt_upgrades_pending)",
          "legendFormat": "Total Pending Updates",
          "range": true,
          "refId": "A"
        }
      ],
      "title": "📈 Total Updates Across All Servers",
      "type": "stat"
    }
  ],
  "schemaVersion": 41,
  "tags": ["debian", "updates", "security"],
  "time": {
    "from": "now-1h",
    "to": "now"
  },
  "timezone": "browser",
  "title": "🔒 Debian Security Updates Dashboard",
  "uid": "debian_updates_dashboard",
  "version": 1
}
{%endraw%}
```


## Troubleshooting

Check the service status:

```bash
sudo systemctl status unattended-upgrades
sudo systemctl list-timers apt-daily-upgrade.timer
```

View recent upgrade logs:

```bash
sudo tail -f /var/log/unattended-upgrades/unattended-upgrades.log
sudo journalctl -u apt-daily-upgrade.service
```

