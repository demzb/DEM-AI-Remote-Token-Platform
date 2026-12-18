# Deployment guide

This repository deploys the upstream FreeLLMAPI container. It contains deployment configuration and documentation; it does not claim ownership of the upstream application code.

## Requirements

- A Linux VPS with a supported 64-bit CPU architecture.
- Docker Engine and the Docker Compose plugin.
- Persistent disk storage and outbound internet access.

## 1. Clone the repository

```bash
git clone https://github.com/demzb/DEM-AI-Remote-Token-Platform.git
cd DEM-AI-Remote-Token-Platform
```

## 2. Configure the encryption key

```bash
cp .env.example .env
openssl rand -hex 32
```

Put the generated value in the ENCRYPTION_KEY field in .env, then restrict access:

```bash
chmod 600 .env
```

Keep the key private and backed up. Preserve the same key and Docker data volume when upgrading or migrating; losing the key may make stored provider credentials unreadable.

## 3. Start the service

```bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs -f freellmapi
```

The service binds to 127.0.0.1:3001 by default. This is intentional: do not publish the dashboard or API directly to the public internet.

## 4. Remote access without buying a domain

For private access, install Tailscale on the VPS and on the devices that need to use the service. Keep the Docker service bound to localhost and configure Tailscale Serve to proxy the local service over your private tailnet. Restrict tailnet membership and access policies to trusted devices and users.

Do not enable a public Funnel endpoint until you have reviewed the upstream authentication model and put suitable access controls in place. A publicly reachable API or dashboard may expose settings and provider credentials.

## 5. Updates and backups

Review upstream release notes before updating:

```bash
docker compose pull
docker compose up -d
```

Back up the Docker volume named dem-ai-freellmapi-data and securely retain the .env file. Never commit database files, API keys, tokens, or the real .env file.

## Upstream software

- Source: https://github.com/apollodb/FreeLLMAPI
- Container image: ghcr.io/tashfeenahmed/freellmapi:latest

Check the upstream project for current installation instructions, security guidance, image tags, and licence notices. The MIT licence in this repository applies only to original deployment files and documentation.
