# DEM AI Remote Token Platform

A self-managed deployment project for operating an always-on, remotely accessible AI API service. It combines an original deployment configuration and operational documentation with the upstream FreeLLMAPI service.

## What this repository provides

- Docker Compose deployment with automatic container restart.
- Persistent SQLite data volume for FreeLLMAPI.
- Environment-based secret configuration.
- A deployment layout suitable for a Linux VPS.
- Operational guidance for backups, updates, security and remote access.

**Important:** FreeLLMAPI is an upstream, separately maintained project. This repository does not claim authorship of its application code. It deploys the upstream container image and provides original configuration and documentation around it.

## Architecture

```text
AI clients / DEM AI applications
            |
     Secure HTTPS access
            |
     Linux VPS / Docker
            |
   FreeLLMAPI container
       |          |
   API + UI    SQLite volume
       |
  Configured AI providers
```

## Requirements

- Ubuntu Server 22.04 or 24.04 (64-bit) or another supported Linux distribution.
- Docker Engine and Docker Compose plugin.
- At least 1 GB RAM recommended for an initial test; 2 GB or more is preferable for a production VPS.
- Persistent disk storage.
- A stable way to provide HTTPS access, such as a properly configured reverse proxy or private access tunnel.

## Quick deployment

1. Install Docker Engine and the Docker Compose plugin on your server.
2. Clone this repository:

   ```bash
   git clone https://github.com/demzb/DEM-AI-Remote-Token-Platform.git
   cd DEM-AI-Remote-Token-Platform
   ```

3. Create a private environment file:

   ```bash
   cp .env.example .env
   ```

4. Generate a strong encryption key and place it in `.env`:

   ```bash
   openssl rand -hex 32
   ```

   Set the output as `ENCRYPTION_KEY`. Keep it private and back it up securely. Losing it can make encrypted provider credentials unreadable.

5. Start the service:

   ```bash
   docker compose up -d
   docker compose logs -f freellmapi
   ```

6. By default, the service binds to the server's loopback interface only. Configure a secure HTTPS reverse proxy or private tunnel before remote use. Do not expose the dashboard or API directly to the public internet without reviewing the upstream security model and access controls.

## Configuration

See [.env.example](.env.example) for the supported deployment variables. Never commit your real `.env`, provider API keys, database files, or encryption keys.

## Data and backups

FreeLLMAPI stores its SQLite data in the Docker volume named `freellmapi-data`, mounted at `/app/server/data`. Keep this volume and the same `ENCRYPTION_KEY` when upgrading or moving the service. Back up the volume and encryption key separately and securely.

## Updating

After reviewing upstream release notes:

```bash
docker compose pull
docker compose up -d
```

For a controlled production deployment, pin a tested upstream image release instead of relying indefinitely on the `latest` tag.

## Security notes

- Keep `.env` private and restrict its file permissions (`chmod 600 .env`).
- Use HTTPS for remote access.
- Use firewall rules; do not expose port 3001 publicly by default.
- Restrict dashboard access. FreeLLMAPI is designed as a local-first, single-user service, not a multi-tenant token-billing platform.
- A multi-user customer dashboard, per-user API keys, quotas and billing would require a separate application layer and security review.

## Upstream project and attribution

- FreeLLMAPI source: https://github.com/apollodb/FreeLLMAPI
- Upstream deployment documentation: https://github.com/apollodb/FreeLLMAPI/blob/main/docs/install.md
- Upstream container image: `ghcr.io/tashfeenahmed/freellmapi:latest`

Refer to the upstream repository for its current licence, notices and application code. This repository's original deployment files are licensed under the MIT License; that licence does not replace or relicense upstream components.

## Project status

Initial deployment scaffold. Remote HTTPS access, monitoring, backup automation and any multi-user token-management layer must be configured and tested before production use.
