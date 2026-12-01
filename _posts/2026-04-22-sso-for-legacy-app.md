---
layout: post
title: "Adding SSO to Legacy Apps Without Touching Their Code"
date: 2026-04-22 07:15:00 +0000
categories: [security]
tags: [nginx,keycloak,iam,sso,oauth2,oidc]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
excerpt: "How to add SSO to legacy apps with OAuth2 Proxy and Keycloak, without touching their code"
---

A common requirement: every internal application must authenticate against a central IdP such as Keycloak, but many are legacy apps or vendor appliances that don't speak OIDC. Some are custom scripts with a basic HTTP interface; none of them know anything about OAuth.

Modifying these applications is often not an option. Some have no source code available. Others are vendor products where "custom integrations" are expensive or simply not offered. And rewriting an old internal tool just to add a login flow rarely makes the priority list.

Here's how you can solve it using OAuth2 Proxy as an authenticating reverse proxy.

## The Situation

You have several internal applications that need protection:

- An internal reporting tool that nobody maintains anymore
- A vendor monitoring dashboard with only basic auth
- Various internal tools that assume "if you're on the network, you're authorized"

The requirement: integrate with Keycloak using OIDC. The constraint: don't modify the applications.

## The Solution

Instead of modifying each application, place an authentication layer in front of them. The architecture is straightforward:

```
User → Nginx (TLS) → OAuth2 Proxy → Application
                          ↓
                      Keycloak
```

The user never reaches the application without authenticating first. OAuth2 Proxy handles the entire OIDC flow—redirects, token validation, session management—and forwards authenticated requests to the backend. The application doesn't know or care that OAuth exists.

## Step-by-Step Deployment

This example protects a simple web application, but the pattern works for anything that speaks HTTP.

### Directory Structure

```
/opt/webapp-auth/
├── docker-compose.yml
├── proxy.conf
├── generate-cookie-secret.sh
├── certs/
│   ├── webapp.example.com.crt
│   └── webapp.example.com.key
└── secrets/
    ├── cookie_secret
    └── client_secret
```

### 1. Generate Secrets

First, create the secrets directory and generate the cookie encryption key with the `generate-cookie-secret.sh` script from the repository:

```bash
mkdir -p /opt/webapp-auth/secrets
chmod 700 /opt/webapp-auth/secrets
cd /opt/webapp-auth

# Cookie secret for session encryption: 32 random bytes, URL-safe base64, mode 600
./generate-cookie-secret.sh
```

The script boils down to this one-liner, if you prefer to run it by hand:

```bash
(umask 077 && head -c 32 /dev/urandom | base64 | tr -d '\n' | tr '+/' '-_' > secrets/cookie_secret)
```

Get the client secret from Keycloak (Clients → your-client → Credentials) and store it. Reading it from the prompt keeps it out of your shell history:

```bash
# Paste the secret when prompted (input is not echoed)
(umask 077; read -rs CS && printf '%s' "$CS" > secrets/client_secret)
```

### 2. Docker Compose Configuration

This is a simplified excerpt; the full configuration (resource limits, healthchecks for every service, a sample Flask backend) is in the repository linked at the end.

```yaml
services:
  nginx:
    image: nginx:1.27-alpine
    container_name: nginx
    restart: unless-stopped
    ports:
      - "443:443"
    depends_on:
      oauth2-proxy:
        condition: service_healthy
    volumes:
      - ./proxy.conf:/etc/nginx/conf.d/default.conf:ro
    secrets:
      - cert_file
      - key_file
    networks:
      - proxy-webapp  # reaches the application
      - proxies       # reaches OAuth2 Proxy
      - public        # receives client traffic
    # Security hardening
    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    tmpfs:
      - /var/cache/nginx:size=10M
      - /var/run:size=1M

  oauth2-proxy:
    image: quay.io/oauth2-proxy/oauth2-proxy:v7.5.1
    container_name: oauth2-proxy
    restart: unless-stopped
    networks:
      - proxies  # reachable by nginx
      - public   # outbound access to Keycloak
    secrets:
      - cookie_secret
      - client_secret
    environment:
      - OAUTH2_PROXY_HTTP_ADDRESS=http://0.0.0.0:4180
      # Keycloak configuration
      - OAUTH2_PROXY_PROVIDER=keycloak-oidc
      - OAUTH2_PROXY_OIDC_ISSUER_URL=https://keycloak.example.com/realms/company-private
      - OAUTH2_PROXY_REDIRECT_URL=https://webapp.example.com/oauth2/callback
      - OAUTH2_PROXY_CLIENT_ID=webapp_app
      - OAUTH2_PROXY_CLIENT_SECRET_FILE=/run/secrets/client_secret
      - OAUTH2_PROXY_COOKIE_SECRET_FILE=/run/secrets/cookie_secret
      # Restrict to company domain
      - OAUTH2_PROXY_EMAIL_DOMAINS=example.com
      # Forward user info to backend
      - OAUTH2_PROXY_SET_XAUTHREQUEST=true
      # Use PKCE for added security
      - OAUTH2_PROXY_CODE_CHALLENGE_METHOD=S256
      # false (default): show an OAuth2 Proxy sign-in page first; true: go straight to Keycloak
      - OAUTH2_PROXY_SKIP_PROVIDER_BUTTON=false
    healthcheck:
      test: ["CMD", "wget", "-q", "-T", "5", "--spider", "http://localhost:4180/ping"]
      interval: 30s
      timeout: 10s
      retries: 3
    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

  # Your legacy/custom application
  webapp:
    image: your-legacy-app:latest
    container_name: webapp
    restart: unless-stopped
    networks:
      - proxy-webapp  # Only nginx shares this network
    # No ports exposed - only reachable through nginx

networks:
  proxy-webapp:
    driver: bridge
    internal: true  # nginx <-> application, no external access
  proxies:
    driver: bridge
    internal: true  # nginx <-> OAuth2 Proxy, no external access
  public:
    driver: bridge

secrets:
  cert_file:
    file: ./certs/webapp.example.com.crt
  key_file:
    file: ./certs/webapp.example.com.key
  cookie_secret:
    file: ./secrets/cookie_secret
  client_secret:
    file: ./secrets/client_secret
```

The image versions are the ones used in the repository at the time of writing; pin them to the current releases when you deploy.

About `cap_drop: ALL` on nginx: if nginx fails to start with `setgid`/`setuid` errors (its master process switches to the `nginx` user for workers), add `SETUID`, `SETGID` and `CHOWN` to `cap_add`, or switch to the `nginxinc/nginx-unprivileged` image.

You may also want `OAUTH2_PROXY_REVERSE_PROXY=true`, which tells OAuth2 Proxy it sits behind a reverse proxy and should honor the `X-Forwarded-*` headers set by nginx.

### 3. Nginx Configuration

Create `proxy.conf`. Again, this is a simplified excerpt: the repository version adds an HTTP→HTTPS redirect server on port 80 (publish `80:80` in the compose file if you want it reachable), HSTS and other security headers, and per-IP rate limiting.

```nginx
server {
    listen 443 ssl;
    server_name webapp.example.com;

    ssl_certificate /run/secrets/cert_file;
    ssl_certificate_key /run/secrets/key_file;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers off;

    # OAuth2 Proxy endpoints
    location /oauth2/ {
        proxy_pass http://oauth2-proxy:4180;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Auth-Request-Redirect $request_uri;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Internal auth check endpoint
    location = /oauth2/auth {
        proxy_pass http://oauth2-proxy:4180;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Uri $request_uri;
        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
    }

    # Protected application
    location / {
        # Authenticate every request
        auth_request /oauth2/auth;
        error_page 401 = /oauth2/sign_in;

        # Capture user identity from OAuth2 Proxy response
        auth_request_set $user $upstream_http_x_auth_request_user;
        auth_request_set $email $upstream_http_x_auth_request_email;

        # Forward user identity to backend application
        proxy_set_header X-Forwarded-User $user;
        proxy_set_header X-Forwarded-Email $email;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $host;

        # Forward to backend application
        proxy_pass http://webapp:8080;
    }

    # Health check endpoint (unauthenticated)
    location /health {
        return 200 'OK';
        add_header Content-Type text/plain;
    }
}
```

### 4. Keycloak Client Configuration

In the Keycloak admin console (v19 and later), create a new client in the `company-private` realm:

1. **Client type**: `OpenID Connect`
2. **Client ID**: `webapp_app`
3. **Client authentication**: `On` (confidential client)
4. **Authentication flow**: `Standard flow`
5. **Valid redirect URIs**: `https://webapp.example.com/oauth2/callback`
6. **Web origins**: `https://webapp.example.com`
7. **Advanced → PKCE method**: `S256`

Copy the client secret from the Credentials tab.

### 5. Deploy

```bash
cd /opt/webapp-auth
docker compose up -d
```

Verify everything is healthy:

```bash
docker compose ps
docker compose logs -f
```

## What Happens When a User Visits

1. User navigates to `https://webapp.example.com`
2. Nginx receives the request and calls `/oauth2/auth`
3. OAuth2 Proxy checks for a valid session cookie—none exists
4. Nginx gets a 401 and redirects to `/oauth2/sign_in`
5. OAuth2 Proxy shows its sign-in page; the user clicks through to Keycloak's login page (with `OAUTH2_PROXY_SKIP_PROVIDER_BUTTON=true`, the redirect to Keycloak is immediate)
6. User authenticates with Keycloak (password, MFA, whatever's configured)
7. Keycloak redirects back to `/oauth2/callback` with an authorization code
8. OAuth2 Proxy exchanges the code for tokens, validates them, creates a session
9. User is redirected to the original URL with a session cookie
10. Nginx calls `/oauth2/auth` again—this time it succeeds
11. OAuth2 Proxy returns user info in response headers
12. Nginx forwards the request to the backend with `X-Forwarded-User` and `X-Forwarded-Email` headers
13. The application receives the request, completely unaware that OAuth happened

## Operational Notes

### Logging and Debugging

Enable verbose logging temporarily if authentication isn't working:

```yaml
environment:
  - OAUTH2_PROXY_LOGGING_LEVEL=debug
```

Check what headers are being forwarded. HTTP headers are not environment variables, so they won't show up in `env`; either enable request logging in the application, or temporarily point nginx at a header-echo backend such as `traefik/whoami`:

```yaml
  webapp:
    image: traefik/whoami
    command: ["--port", "8080"]
    networks:
      - proxy-webapp
```

Browse to the application after signing in: `whoami` prints the request headers it received, including `X-Forwarded-User` and `X-Forwarded-Email`.

### Session Management

Sessions are stored in cookies by default. For multiple replicas or longer sessions, configure Redis:

```yaml
environment:
  - OAUTH2_PROXY_SESSION_STORE_TYPE=redis
  - OAUTH2_PROXY_REDIS_CONNECTION_URL=redis://redis:6379
```

Sessions stored in Redis are sensitive: protect Redis with a password and, where the traffic leaves the host, TLS (`rediss://` URL).

### Multiple Applications

To protect multiple applications, you have two options:

**Option A**: Separate OAuth2 Proxy per application (simpler, more isolated)

**Option B**: Shared OAuth2 Proxy with path-based routing (more complex, shared sessions)

Option A is usually the better default—each application gets its own stack, its own secrets, its own failure domain.

### Restricting Access

Limit access to specific groups or roles in Keycloak:

```yaml
environment:
  - OAUTH2_PROXY_ALLOWED_GROUPS=/webapp-users
```

This requires the groups to be present in the token: add a **Group Membership** mapper to the client (token claim name `groups`), and use the full group path (`/webapp-users`) when "Full group path" is enabled, which is the mapper's default.

Or restrict to specific email addresses:

```yaml
environment:
  - OAUTH2_PROXY_AUTHENTICATED_EMAILS_FILE=/config/allowed_emails.txt
```

### Health Checks and Monitoring

The `/ping` endpoint on OAuth2 Proxy returns 200 when healthy. Port 4180 is not published on the host, so check it from the nginx container, which shares a network with OAuth2 Proxy:

```bash
docker compose exec nginx wget -qO- http://oauth2-proxy:4180/ping
```

### Backup and Recovery

Critical files to backup:

- `docker-compose.yml`
- `proxy.conf`
- `secrets/` directory

The session cookies are encrypted with `cookie_secret`. If you lose it, all users will need to re-authenticate—annoying but not catastrophic.

## Security Considerations

**Network isolation is critical.** The backend application must not be reachable except through Nginx. The application sits only on the `internal: true` network `proxy-webapp`, which prevents direct access.

**Header spoofing.** The application trusts `X-Forwarded-User`. An attacker who can reach the application directly could spoof this header. Network isolation prevents this.

**Secret rotation.** Rotate `client_secret` and `cookie_secret` periodically. After rotating `cookie_secret`, all sessions are invalidated.

**Keep images updated.** OAuth2 Proxy and Nginx receive security updates. Pin to specific versions but update regularly:

```bash
docker compose pull
docker compose up -d
```

## Conclusion

This pattern can save you countless hours. Instead of begging vendors for OAuth support or rewriting legacy applications, you can now deploy an authenticating proxy in front of them. The application doesn't change. The users get SSO. Security is happy.

The same approach works for:

- Legacy PHP/Java/whatever applications
- Vendor appliances with web interfaces
- Internal tools that were never meant to be exposed
- Anything that speaks HTTP

One proxy configuration, and suddenly that ancient application is part of your modern SSO infrastructure.

The code is available at <https://github.com/AlphaJerboa/secure-infra-toolkit/tree/main/stacks/oauth2-proxy-keycloak>.
