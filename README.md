# n8n 3 Self Hosted on Railway

Deploy latest stable n8n 3 with PostgreSQL in one click. Simple, cost effective automation for personal projects, freelancers and small businesses, without managing a VPS.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-3-1?referralCode=gyhoiJ)

![n8n editor](https://raw.githubusercontent.com/ninja-templates/icons/main/n8n-editor.png)

## Why this template

- Latest stable n8n 3 line, 3.7.6 at last check
- Only two services, so idle cost stays low
- PostgreSQL persistence instead of fragile local-only storage
- Zero required deploy fields
- Healthcheck, persistent volume and private networking included
- Perfect for AI agents, webhooks, scheduled jobs and business automation

### Use cases

- Capture leads from forms and send them to CRM, email or WhatsApp
- Turn support emails into tickets, summaries and draft replies
- Sync orders, invoices and customer records between tools
- Schedule reports and send them to Slack, Telegram or email
- Build a chat AI agent connected to your APIs and documents

## Architecture

| Service | Role |
|---|---|
| n8n | Editor, API, webhooks and executions |
| PostgreSQL | Workflows, credentials and execution history |

Private networking connects both services. Persistent volumes keep n8n data and database records across redeploys.

## n8n 2 vs n8n 3

| | n8n 2 | n8n 3 |
|---|---|---|
| Best for | Existing 2.x workflows and compatibility | New projects and latest features |
| Version line | Maintenance 2.x line | Latest stable 3.x line |
| Services | n8n + PostgreSQL | n8n + PostgreSQL |
| Cost | Lower, two services | Lower, two services |
| AI chat | Chat Trigger + AI Agent | Chat Trigger + AI Agent, newest node updates |
| Recommendation | Stay here only when a workflow depends on 2.x behavior | Start here for new automation |

**Choose n8n 2** when you are migrating carefully, maintaining client workflows, or testing compatibility before upgrading.

**Choose n8n 3** when starting fresh, building AI agents, or wanting the newest editor, nodes and fixes.

## Simple n8n 3 vs n8n Workers Pro

| | Simple n8n 3 | n8n Workers Pro |
|---|---|---|
| Services | n8n + PostgreSQL | Main + Worker + Runner + PostgreSQL 18 + Redis |
| Best for | Personal, freelance and small business workflows | Heavy executions and production traffic |
| Webhooks | Great for normal volume | Better when many webhooks arrive together |
| Code nodes | Runs inside main n8n service | JavaScript/Python isolated in task runner |
| Scaling | Vertical, increase service resources | Add worker capacity for queue execution |
| Cost | Lowest | Higher because five services stay online |
| Recommendation | Start simple | Upgrade when executions queue, time out or block the editor |

**Choose simple n8n 3** for lead capture, notifications, CRM updates, scheduled reports, AI chat agents and most small business automation.

**Choose Workers Pro** for high volume webhooks, long running jobs, many simultaneous executions, heavy Code nodes, or a team depending on n8n every day.


## Deploy in minutes

1. Click **Deploy on Railway**.
2. Railway creates the services, private networking, volumes and generated secrets.
3. Open the n8n domain, create your owner account, then build or import your first workflow.

No required deploy fields. No database connection string to copy. No Redis password to invent.

## Build AI agents with chat

n8n includes **Chat Trigger** and **AI Agent** nodes. Connect your model provider, add tools and memory, then chat with an agent that can search, query APIs, update records, send messages or run multi step workflows.

Good first agents:

- Support assistant that answers from your docs and creates a ticket when unsure
- Sales assistant that qualifies leads and updates your CRM
- Operations assistant that checks orders, invoices or inventory
- Personal assistant that reads email, summarizes tasks and schedules follow ups

## Backups and safety

- Export important workflows regularly.
- Keep your n8n encryption key backed up. Credentials cannot be decrypted without it.
- Use Railway volume backups where your plan supports them.
- Test workflow changes before activating production webhooks.


## FAQ

**Is this good for production?** Yes for normal workflow volume. Move to Workers Pro when executions become heavy or highly concurrent.

**Can I build AI chat agents?** Yes. Use Chat Trigger, AI Agent, memory, tools and your preferred model provider.

**What will it cost?** Railway usage based pricing. Two services cost less than queue mode, but exact cost depends on memory, executions and uptime.

## Other n8n templates

- Simple cost effective n8n 3: https://railway.com/deploy/n8n-3-1?referralCode=gyhoiJ
- n8n Workers Pro queue mode: https://railway.com/deploy/n8n-workers-1?referralCode=gyhoiJ
- n8n 2 maintenance line: https://railway.com/deploy/n8n-2-1?referralCode=gyhoiJ

Keywords: n8n self hosted, n8n 3, n8n 2, n8n workers, n8n queue mode, n8n AI agent, n8n chat, workflow automation, Railway template.
