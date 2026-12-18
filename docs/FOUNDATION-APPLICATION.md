# Hosting Foundation Project Description

## Project name

DEM AI Remote Token Platform

## What the server will run

The server will run a self-managed AI API service using Docker on Ubuntu Linux. The initial deployment uses the upstream FreeLLMAPI container image, with original deployment configuration and operational documentation maintained in this repository.

The service will provide an OpenAI-compatible API endpoint and web dashboard for connecting configured AI model providers. The deployment is designed to use persistent storage for its SQLite database, automatic container restart, and secure remote access through HTTPS or a private access tunnel.

The project is intended for AI application development, testing, research and integration with tools such as CISA preparation, internal-audit applications and an Excel AI assistant. The initial release is a single-user deployment. Any future multi-user token issuance, quotas or billing will be developed as a separate application layer and reviewed for security before use.

## Project licence

The original deployment files in this repository are released under the MIT License. FreeLLMAPI and all other third-party components remain under their respective licences and terms.

## Source repository

https://github.com/demzb/DEM-AI-Remote-Token-Platform

## Resource request

Preferred starting allocation: 2 vCPU, 2–4 GB RAM and at least 20 GB persistent SSD storage. A smaller allocation may be used for an initial compatibility test, but performance and reliability must be evaluated before production use.

## Operational safeguards

- No provider API keys or server secrets are stored in this public repository.
- Encryption keys are supplied through private environment variables.
- Persistent application data is stored separately from the container.
- The API is bound to loopback by default until secure remote access is configured.
- Backups and updates will preserve the encryption key and application data.
