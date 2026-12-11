# Dashboard — Architecture Overview

> Documentation only. This repository contains **no source code, configuration, credentials or business data**.

## Purpose
An internal **web dashboard** for operations and finance teams. It consolidates data from several business tools into one place:

- KPI and reporting views with charts and sortable tables
- Order and refund management helpers
- Scheduled background jobs (report generation, synchronisations, e-mail notifications)
- PDF report generation and file exchange with partners
- Role-based access to each section

## Architecture

```mermaid
flowchart LR
    USER[Browser] --> PROXY[Reverse proxy / TLS]
    PROXY --> WEB[Web app: UI + API routes]
    WEB --> GQL[GraphQL engine]
    GQL --> DB[(PostgreSQL)]
    WEB --> AUTH[Authentication]
    JOBS[Scheduled workers] --> GQL
    JOBS --> EXT[Business tool APIs: e-commerce, CRM, accounting, docs, spreadsheets]
    WEB --> EXT
    JOBS --> MAIL[Mailer]
```

| Layer | Role |
|---|---|
| Reverse proxy | TLS termination, single public entry point |
| Web app | Server-rendered UI and server-side API routes |
| GraphQL engine | Typed data access with permission rules over the database |
| Database | Application data, migrations and metadata versioned |
| Workers | Cron-style jobs that call external APIs and write results back |

## Languages & stack
- **TypeScript / JavaScript** — React, Next.js (App Router), Node.js
- **CSS** — Tailwind CSS, Radix UI components, Recharts for charts
- **GraphQL** — Hasura engine over **PostgreSQL**
- **Infrastructure** — Docker / Docker Compose, Nginx, PM2

## Security design
- Authenticated sessions with role-based access control on pages, API routes and GraphQL permissions.
- Secrets, TLS certificates and API tokens are kept out of the repository and injected at deploy time.
- The database and GraphQL admin console are not exposed publicly.
- Server-side validation for all inputs, with API calls to third parties made only from the server.
- Minimal, scoped API credentials per integration, and rotated regularly.
- Dependency audits and pinned lockfiles.
