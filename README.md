# n8n 3 Self Hosted on Railway

Simple cost effective n8n 3 automation with PostgreSQL. Best for personal and small business workflows.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-3-1?referralCode=gyhoiJ)

## Why use this template

- 3.7.6 latest stable at last check
- Zero required deploy fields on Railway
- PostgreSQL persistence, private networking, generated secrets
- Healthcheck and persistent volumes wired for Railway
- Chat Trigger and AI Agent workflows supported for AI chat automation

## Architecture

| Service | Role |
|---|---|
| n8n | Editor, API, webhooks, executions |
| PostgreSQL | Workflows, credentials, execution history |

## Local reference

`docker-compose.yml` is a simplified architecture reference. The Railway template includes the production wiring, generated secrets, healthchecks, volumes and private networking.

## Choose the right n8n template

- Simple cost effective n8n 3: https://railway.com/deploy/n8n-3-1?referralCode=gyhoiJ
- n8n Workers Pro queue mode: https://railway.com/deploy/n8n-workers-1?referralCode=gyhoiJ
- n8n 2 maintenance line: https://railway.com/deploy/n8n-2-1?referralCode=gyhoiJ

Keywords: n8n self hosted, n8n 3, n8n workers, n8n queue mode, n8n AI agent, n8n chat, workflow automation, Railway template.
