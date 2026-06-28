# Agentic CyberSecurity Platform

Agentic CyberSecurity Platform is a full-stack security operations platform for case management, alert triage, enrichment, playbook execution, knowledge handling, and agent-assisted workflow automation.

This repository contains the complete platform:

- `backend/` for the Django API, background workers, integrations, mock data, and domain logic
- `frontend/` for the React + Vite user interface
- `deploy/asp-compose/` for the single-host Docker Compose deployment
- `custom/` hooks for local modules, playbooks, SIEM definitions, and extra Python packages
- `docs/` for design and product material

## Deploy It

The recommended deployment path is the Docker Compose package under `deploy/asp-compose/`. It runs the platform on one host with HTTPS at the edge and PostgreSQL.

### Prerequisites

- Docker Desktop or Docker Engine with Compose support
- Enough disk space for the database, object storage, and logs
- A browser that can reach the host over HTTPS
- Optional: a real hostname and certificate if you do not want the self-signed demo certificate

### Quick start

1. Open `deploy/asp-compose/`.
2. Run the init script. If `.env` does not exist, it is created from `.env.example` with generated secrets.

	```bash
	./scripts/init.sh
	```

3. If you need extra Python dependencies for custom modules or playbooks, place them in `custom/requirements.txt` and pass pip arguments through the init script.

	```bash
	./scripts/init.sh --index-url https://pypi.org/simple
	```

4. If you need a proxy, set the usual environment variables before running init.

	```bash
	HTTP_PROXY=http://proxy.example:8080 HTTPS_PROXY=http://proxy.example:8080 \
	./scripts/init.sh --index-url https://pypi.org/simple
	```

5. Create an administrator after the stack is up.

	```bash
	docker compose exec asp-web python manage.py createsuperuser
	```

6. Open the frontend in your browser using the host and HTTPS port from `.env`.

### Important deployment notes

- The frontend only serves HTTPS.
- If `certs/asp.crt` and `certs/asp.key` do not exist, the frontend generates a self-signed certificate on first start.
- The default certificate SANs include the configured public hostname, `localhost`, and `127.0.0.1`.
- Management UIs for Redis Stack and RustFS are exposed on their own ports by design.
- Do not leave placeholder values in `.env`; the init script refuses to start with obvious placeholder secrets.

### Demo data

The repository includes a mock data importer under `backend/mock/import_mock_data.py`. It seeds a realistic demo workload with cases, alerts, artifacts, enrichments, knowledge, and playbooks.

Because the backend image excludes `backend/mock/`, you may need to copy or mount that folder into the running backend container before invoking the importer.

## Architecture

The platform is split into a thin browser client, a Django API layer, worker processes, and external state services.

```mermaid
flowchart LR
  U[User Browser] --> F[Frontend\nReact + Vite + Ant Design + Nginx]
  F --> W[Web API\nDjango WSGI + Gunicorn]
  F --> A[ASGI API\nDjango ASGI + Uvicorn]
  W --> P[(PostgreSQL)]
  A --> P
  W --> R[(Redis Stack)]
  A --> R
  W --> S[(RustFS S3 Storage)]
  A --> S
  W --> X[Background Workers]
  X --> P
  X --> R
  X --> S
```

### Frontend

The frontend is a React application built with Vite and styled with Ant Design.

It provides the operator experience for:

- authentication and session handling
- dashboard summaries
- cases
- alerts
- artifacts
- enrichments
- playbooks
- knowledge records
- system settings

The frontend uses the API at `/api/` and renders the secure UI over HTTPS.

### Backend

The backend is a Django application split into domain-focused apps. The main API entry points live under `/api/` and are shared by the web and ASGI services.

Core backend domains include:

- `accounts` for users, authentication, API keys, LDAP, and permissions
- `dashboard` for overview metrics
- `cases` for investigations and case workflows
- `alerts` for incoming security events and alert triage
- `artifacts` for entities, indicators, and evidence items
- `enrichments` for enrichment results and external lookups
- `playbooks` for automation definitions and execution
- `knowledge` for reusable analytical knowledge
- `comments` for collaboration on operational records
- `attachments` for uploaded files and stored evidence
- `audit` for activity tracking
- `inbox` for operator task intake
- `webhook` for inbound or outbound integration events
- `settings` for platform configuration
- `mcp` and `agentic` for agent-oriented workflows and integrations
- `common` for shared API, pagination, logging, and helper code

### Background workers

The Compose stack runs dedicated worker processes for long-running automation tasks:

- module worker
- case analysis worker
- playbook worker
- ELK action worker

These workers let the UI stay responsive while automation and analysis continue in the background.

### State and storage services

# Agentic CyberSecurity Platform

Agentic CyberSecurity Platform is a full-stack SOC workflow platform for case management, alert triage, artifact enrichment, AI-assisted analysis, playbook automation, and knowledge capture.

This repository contains the full product surface:

- `backend/` for the Django API, worker processes, integrations, demo data, and domain logic
- `frontend/` for the React + Vite user interface
- `deploy/asp-compose/` for the single-host Docker Compose deployment
- `custom/` for local modules, playbooks, SIEM definitions, and extra Python packages
- `docs/` for supporting product and design material

## What To Say In A Demo

Use the script below when you want to explain the system conversationally without losing the technical detail.

### End-To-End Workflow

1. The analyst logs into the platform.

	“The workflow starts in the frontend at `frontend/src/App.tsx`. From there, the analyst works in Cases, Alerts, Artifacts, Enrichments, Playbooks, the Knowledge Base, and System Settings. Every action in the UI talks to the backend APIs.”

2. A security event enters the platform.

	“A real event can come from a suspicious login, malware detection, a malicious file upload, a firewall alert, or an AWS GuardDuty finding. ASP accepts that event through a REST API, a webhook from an external tool like Splunk or Kibana, or another integration. At this point, it is just raw security data.”

3. Alert processing turns raw data into investigation data.

	“The backend receives the event and starts processing it in `backend/apps/agentic/services/alerts.py`. It creates an Alert record, checks whether the alert belongs to an existing Case, and reuses that Case if one already exists. If not, it creates a new one.

	Next, the platform extracts Artifacts such as IP addresses, usernames, domain names, URLs, and hashes. Those artifacts are linked back to the Alert, enrichment data is attached, and the platform schedules AI analysis. That service is the bridge between raw security events and structured investigation data.”

4. Case analysis is queued as a background job.

	“Instead of calling the AI directly and making the analyst wait, ASP creates a `CaseAnalysisJob` in `backend/apps/agentic/services/cases.py` and stores it in PostgreSQL. Think of it as adding a task like 'Investigate Case #42' with a status of Pending. The web request finishes immediately while the AI keeps working in the background.”

5. The case analysis worker gathers context.

	“A background worker watches PostgreSQL for pending jobs. When it finds one, it runs `backend/apps/agentic/analysis/service.py`. Before asking the model anything, it collects everything needed for reasoning: the Case, all related Alerts, every Artifact, previous Knowledge Base entries, and any extra investigation context. By the time the prompt is built, the worker already has the full picture.”

6. The LLM performs the investigation.

	“Still inside `backend/apps/agentic/analysis/service.py`, the worker builds a structured prompt and sends it to the LLM. The model returns the Verdict, Severity, Business Impact, Priority, Confidence Score, and a full Investigation Report. Those results are written directly back to the Case in the database.”

7. Playbook workers run automation.

	“In parallel, another worker continuously checks for pending playbook executions. A playbook is a standardized incident response workflow for threats like phishing, malware, or ransomware. Inside `backend/apps/agentic/services/playbooks.py`, the worker claims a pending run, loads the playbook dynamically by name, executes it, and records whether it succeeded or failed. Every execution moves through states like Pending, Running, Success, and Failed.”

8. The module engine listens for external events.

	“Another background service, `backend/apps/agentic/runtime/module_engine.py`, runs continuously and listens to Redis Streams. When a new message arrives, custom module scripts can react to it. Those modules can create Alerts, update Cases, modify Artifacts, trigger Playbooks, or integrate with external systems without changing the core application. That makes the platform highly extensible.”

9. The analyst sees the final result in the UI.

	“Once analysis and automation are complete, the frontend shows the updated Case. The analyst can review the AI Verdict, Severity, Confidence Score, Knowledge Base matches, enrichment results, and the full Investigation Report in a single dashboard.”

### Closing Script

“So the full workflow is: a raw security event enters the platform, ASP converts it into structured investigation data, background workers and AI analyze it, playbooks automate the response, and the analyst gets everything back through one unified dashboard.”

## Agent Workflow In The Platform

The platform uses four major agent types.

### 1. Module Agents

Purpose: integration layer.

Base class: `BaseModule`.

What they do:

- subscribe to a Redis Stream
- read one message at a time
- execute custom logic

These agents let external systems push events into ASP without modifying the core application.

### 2. Case Analysis Agent

Purpose: AI investigation.

What it does:

- reads the Case
- reads related Knowledge
- builds an LLM prompt
- sends the prompt to the model
- receives the AI output

It writes back:

- Verdict
- Severity
- Impact
- Priority
- Confidence
- Investigation Report

This is the platform’s main reasoning agent.

### 3. Playbook Agents

Purpose: automation.

Base class: `BasePlaybook`.

They are loaded dynamically by name and execute workflows such as:

- Investigation
- Notifications
- Ticket Creation
- Threat Intelligence
- Knowledge Extraction

Every playbook returns Success, Failure, Remarks, or platform updates.

### 4. Knowledge And Enrichment Agents

These are specialized playbooks that add context to investigations.

Examples:

- Investigation
- Knowledge Extraction
- Threat Intelligence Enrichment
- Case Summary
- CMDB Enrichment

Built-in implementations live in:

- `backend/playbooks/investigation.py`
- `backend/playbooks/knowledge_extraction.py`
- `backend/playbooks/threat_intelligence_enrichment.py`

## What Enrichment Means

Enrichment adds useful context to an alert or artifact so analysts can investigate faster.

For example, if the platform receives an alert with a suspicious IP like `185.199.110.153`, that value alone does not tell the analyst much. ASP can enrich it by querying threat intelligence databases, internal logs, DNS records, geolocation services, and malware databases.

That can answer questions like:

- Is this IP malicious?
- Which country is it from?
- Is it associated with ransomware groups?
- Has it appeared in previous attacks?
- What domain does it belong to?
- Has it communicated with our systems before?

## Information Flow

Everything in ASP revolves around Cases and Alerts.

1. A raw security event arrives and an Alert is created.
2. The platform checks whether the Alert belongs to an existing Case.
3. If yes, the Case is reused. If no, a new investigation is created.
4. Artifacts such as IPs, users, hashes, and URLs are extracted, normalized, and deduplicated before being attached.
5. Enrichments are attached and later become threat intelligence results.
6. The Case Analysis Agent reads the Case, Alerts, Artifacts, and Knowledge Base, then stores AI output directly on the Case.
7. Knowledge Extraction runs only if the Case already has an analyst verdict.
8. Threat Intelligence Enrichment iterates through every unique Artifact and stores each provider result as an enrichment row linked to the Case.
9. Every playbook execution is tracked as a record with states like Pending, Running, Success, and Failed.
10. Custom module scripts can emit events, consume events, and modify platform data without changing the application core.

## How The Platform Remembers

ASP is stateful, not conversational.

It does not remember investigations by keeping an AI chat alive. Instead, it persists everything in infrastructure:

- PostgreSQL stores Cases, Alerts, Artifacts, Enrichments, Playbook Runs, and Knowledge Base records.
- Redis Streams act as the message queue for background workers and module agents.
- When reasoning is needed, the platform retrieves the relevant records, builds a structured prompt, sends it to the LLM, and stores the structured output back in the database.

That means the platform’s memory comes from records and queued events, not from a live chat history. This makes it reliable, scalable, and able to resume work after restarts.

## Architecture

The platform is split into a thin browser client, a Django API layer, worker processes, and external state services.

```mermaid
flowchart LR
  U[User Browser] --> F[Frontend\nReact + Vite + Ant Design + Nginx]
  F --> W[Web API\nDjango WSGI + Gunicorn]
  F --> A[ASGI API\nDjango ASGI + Uvicorn]
  W --> P[(PostgreSQL)]
  A --> P
  W --> R[(Redis Stack)]
  A --> R
  W --> S[(RustFS S3 Storage)]
  A --> S
  W --> X[Background Workers]
  X --> P
  X --> R
  X --> S
```

## Frontend

The frontend is a React application built with Vite and styled with Ant Design.

It provides the operator experience for:

- authentication and session handling
- dashboard summaries
- cases
- alerts
- artifacts
- enrichments
- playbooks
- knowledge records
- system settings

The frontend uses the API at `/api/` and serves the secure UI over HTTPS.

## Backend

The backend is a Django application split into domain-focused apps. The main API entry points live under `/api/` and are shared by the web and ASGI services.

Core backend domains include:

- `accounts` for users, authentication, API keys, LDAP, and permissions
- `dashboard` for overview metrics
- `cases` for investigations and case workflows
- `alerts` for incoming security events and alert triage
- `artifacts` for entities, indicators, and evidence items
- `enrichments` for enrichment results and external lookups
- `playbooks` for automation definitions and execution
- `knowledge` for reusable analytical knowledge
- `comments` for collaboration on operational records
- `attachments` for uploaded files and stored evidence
- `audit` for activity tracking
- `inbox` for operator task intake
- `webhook` for inbound or outbound integration events
- `settings` for platform configuration
- `mcp` and `agentic` for agent-oriented workflows and integrations
- `common` for shared API, pagination, logging, and helper code

## Background Workers

The Compose stack runs dedicated worker processes for long-running automation tasks:

- module worker
- case analysis worker
- playbook worker
- ELK action worker

These workers keep the UI responsive while analysis and automation continue in the background.

## State And Storage Services

- PostgreSQL stores relational platform data.
- Redis Stack provides caching and runtime coordination.
- RustFS provides S3-compatible object storage for attachments and generated files.

## Deploy It

The recommended deployment path is the Docker Compose package under `deploy/asp-compose/`. It runs the platform on one host with HTTPS at the edge and PostgreSQL.

### Prerequisites

- Docker Desktop or Docker Engine with Compose support
- Enough disk space for the database, object storage, and logs
- A browser that can reach the host over HTTPS
- Optional: a real hostname and certificate if you do not want the self-signed demo certificate

### Quick Start

1. Open `deploy/asp-compose/`.
2. Run the init script. If `.env` does not exist, it is created from `.env.example` with generated secrets.

	```bash
	./scripts/init.sh
	```

3. If you need extra Python dependencies for custom modules or playbooks, place them in `custom/requirements.txt` and pass pip arguments through the init script.

	```bash
	./scripts/init.sh --index-url https://pypi.org/simple
	```

4. If you need a proxy, set the usual environment variables before running init.

	```bash
	HTTP_PROXY=http://proxy.example:8080 HTTPS_PROXY=http://proxy.example:8080 \
	./scripts/init.sh --index-url https://pypi.org/simple
	```

5. Create an administrator after the stack is up.

	```bash
	docker compose exec asp-web python manage.py createsuperuser
	```

6. Open the frontend in your browser using the host and HTTPS port from `.env`.

### Important Deployment Notes

- The frontend only serves HTTPS.
- If `certs/asp.crt` and `certs/asp.key` do not exist, the frontend generates a self-signed certificate on first start.
- The default certificate SANs include the configured public hostname, `localhost`, and `127.0.0.1`.
- Management UIs for Redis Stack and RustFS are exposed on their own ports by design.
- Do not leave placeholder values in `.env`; the init script refuses to start with obvious placeholder secrets.

### Demo Data

The repository includes a mock data importer under `backend/mock/import_mock_data.py`. It seeds a realistic demo workload with cases, alerts, artifacts, enrichments, knowledge, and playbooks.

Because the backend image excludes `backend/mock/`, you may need to copy or mount that folder into the running backend container before invoking the importer.

## Repository Layout

- `backend/asp/` contains Django settings, URL routing, and ASGI/WSGI entry points
- `backend/apps/` contains the domain apps
- `backend/mock/` contains the synthetic SIEM and demo data generators
- `backend/playbooks/` contains built-in playbook logic
- `frontend/src/` contains the React application
- `deploy/asp-compose/` contains the production-style Compose deployment
- `docs/` contains supporting documentation and product material

## Development Commands

Frontend:

```bash
cd frontend
pnpm install
pnpm build
pnpm lint
```

Backend:

```bash
cd backend
python manage.py check
python manage.py migrate
python manage.py createsuperuser
```

If you are working inside the Docker Compose deployment, prefer running management commands through `docker compose exec` so they execute inside the same environment as the running services.

## Operational Notes

- Logs are written to `deploy/asp-compose/logs/` and are also available from `docker compose logs`.
- Static files are collected into a shared volume and served by the frontend container.
- The frontend container serves the UI over HTTPS only.
- If the browser shows an old favicon after a change, hard refresh once to clear cached browser assets.
- If you change custom code or dependencies, restart the relevant worker or web services after the change is loaded.

## Troubleshooting

- If a service stays unhealthy, check `docker compose ps` and the service logs first.
- If the frontend fails health checks, verify the certificate files, the HTTPS port, and that the web and ASGI services are healthy.
- If database or Redis startup blocks the stack, confirm the generated secrets in `.env` are valid and not placeholders.
- If uploads or generated files fail, check the RustFS credentials and bucket settings.
- If custom definitions are not picked up, refresh runtime definitions in the UI or restart the affected worker.


