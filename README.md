# Week 2: Harden Nginx, HTTPS Headers & Docker Setup

Hardened container and reverse-proxy configuration for [Placement.pk](https://placement.pk/dashboard/candidate/virtual-internships/workspace/4/44) (Week 2: Log Hunting & Server Hardening).

## What Was Hardened
- **Multi-stage Docker build (`Dockerfile`):** Builds in `node:20-alpine`, copies only built output into `nginx:1.27-alpine`, runs as non-root `appuser`, and defines a `HEALTHCHECK` on `https://127.0.0.1:8443/health`.
- **TLS & headers (`nginx.conf`):** Disables `server_tokens`, enforces `TLSv1.2 TLSv1.3`, redirects port `8080` to `8443`, and sets `Strict-Transport-Security`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Content-Security-Policy` (`frame-ancestors 'none'`).
- **Dotfile & auth protection:** Blocks hidden files (`/.env`, `/.git`) via `location ~ /\. { deny all; }` and rate-limits `/api/auth/` (`5r/m`, `burst=10 nodelay`) against brute-force attacks (MITRE ATT&CK T1110).

## Local Test Certs (Not for Production)
Generate self-signed certificates locally before running Nginx:

```bash
mkdir -p certs
openssl req -x509 -nodes -newkey rsa:2048 -days 30 \
  -keyout certs/privkey.pem \
  -out certs/fullchain.pem \
  -subj "/CN=localhost"
