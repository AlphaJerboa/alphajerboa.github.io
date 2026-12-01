---
layout: post
title: "Monitor Docker Container Logs with Wazuh's Journald Support"
date: 2024-09-07 12:35:00 +0000
categories: [container, security]
tags: [docker, wazuh]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "Centralizing Container Logs: Wazuh Journald + Docker Log Driver Setup"
---

Container log monitoring just got easier with Wazuh 4.8+ journald support.
Since Wazuh 4.8, the agent can collect log messages directly from journald, and when paired with Docker's journald log driver, you can now centralize all your container logs directly into Wazuh.
This powerful combination opens up new possibilities for creating tailored decoders and custom alert rules specific to your containerized environments.

Let's set up your Docker environment.

## Method 1: Global Configuration with Docker Daemon

Configure Docker daemon to use journald as the default logging driver for all containers.

### Step 1: Configure the Docker Daemon

Create or edit the Docker daemon configuration file at `/etc/docker/daemon.json`:

```json
{
  "log-driver": "journald"
}
```

### Step 2: Restart Docker

Apply the changes by restarting the Docker daemon:

```bash
sudo systemctl restart docker
```

**Important**: This change only affects newly created containers. Existing containers will continue using their current logging driver until they're recreated.

## Method 2: Per-Container Configuration

If you prefer more granular control, you can specify the journald driver for individual containers.

### Using Docker CLI

```bash
docker run --log-driver=journald --name my-app nginx:latest
```

#### Common Log Options

```bash
{%raw%}
docker run --log-driver=journald \
  --log-opt tag="{{.Name}}/{{.ID}}" \
  --log-opt labels=environment,version \
  --log-opt env=APP_ENV,DEBUG_LEVEL \
  nginx:latest
{%endraw%}
```

The available options include:

- **tag**: Custom identifier for log entries (supports Go templates)
- **labels**: Include specific container labels in log entries
- **env**: Include specific environment variables in log entries
- **env-regex**: Include environment variables matching a regex pattern
- **labels-regex**: Include labels matching a regex pattern

### Using Docker Compose

For docker-compose deployments, add the logging configuration to your service definition:

```yaml
{%raw%}
services:
  web:
    image: nginx:latest
    logging:
      driver: journald
  
  api:
    image: my-api:latest
    logging:
      driver: journald
      options:
        tag: "api-service"
{%endraw%}
```

#### Docker Compose with Advanced Options

```yaml
{%raw%}
services:
  app:
    image: my-app:latest
    labels:
      - "environment=production"
      - "service=web"
    environment:
      - APP_ENV=production
      - LOG_LEVEL=info
    logging:
      driver: journald
      options:
        tag: "{{.ImageName}}/{{.Name}}"
        labels: environment,service
        env: APP_ENV,LOG_LEVEL
{%endraw%}
```

## Viewing and Analyzing Your Logs

Once your containers are configured to use journald, you can leverage the powerful journalctl command to view and analyze logs.

### Basic Log Viewing

```bash
# View logs for a specific container
journalctl CONTAINER_NAME=my-app

# View logs for all Docker containers (this also includes the Docker daemon's own logs)
journalctl -u docker.service

# List the container names present in the journal
journalctl -F CONTAINER_NAME

# Follow logs in real-time
journalctl -f CONTAINER_NAME=my-app
```

### Advanced Filtering

```bash
# View logs from the last hour
journalctl CONTAINER_NAME=my-app --since "1 hour ago"

# Filter by stream: the journald driver logs stderr with PRIORITY=3 and stdout with PRIORITY=6
journalctl CONTAINER_NAME=my-app PRIORITY=3

# Combine multiple filters (here the "api" service tagged in the Compose example above)
journalctl CONTAINER_TAG=api-service \
  PRIORITY=3 \
  --since "2023-01-01" \
  --until "2023-01-31"
```


## Collecting the Logs with the Wazuh Agent

With journald support (Wazuh 4.8+), add a `localfile` block to the agent configuration (`/var/ossec/etc/ossec.conf`). The filter below only keeps journal entries that carry a `CONTAINER_NAME` field, i.e. entries written by Docker's journald driver:

```xml
<localfile>
  <location>journald</location>
  <log_format>journald</log_format>
  <filter field="CONTAINER_NAME">.+</filter>
</localfile>
```

Then restart the agent:

```bash
sudo systemctl restart wazuh-agent
```

The filter syntax and options may differ between releases, so check the Wazuh documentation for your version.

## Best Practices and Considerations

### Performance Considerations

While journald is efficient, consider these factors for high-volume logging scenarios:

- **Log level filtering**: Configure your applications to log appropriately for the environment
- **journald configuration**: Tune `/etc/systemd/journald.conf` for your storage and retention needs
- **Disk space**: Monitor disk usage, especially in `/var/log/journal/`


### Log Retention

Configure journald retention in `/etc/systemd/journald.conf`:

```ini
[Journal]
SystemMaxUse=2G
MaxRetentionSec=1month
MaxFileSec=1week
MaxFileSize=100M
RateLimitIntervalSec=30s
RateLimitBurst=10000
```

`SystemMaxUse=` caps the total disk space used by the persistent journal. Keep journald rate limiting in mind too: a chatty container can hit `RateLimitBurst=` within `RateLimitIntervalSec=`, and journald then drops messages (including other services' messages from the same source). Adjust these values to your log volume and restart `systemd-journald` to apply them.

