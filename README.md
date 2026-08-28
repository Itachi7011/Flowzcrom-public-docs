<div align="center">

# Flowzcrom
### Enterprise Cron & Scheduled Task Orchestration Platform

**Reliable scheduled job execution with dependency chains, custom response assertions, outbound webhooks, public status pages, and AI-assisted failure diagnosis — with a deterministic fallback for every AI feature.**

[![Status](https://img.shields.io/badge/status-in%20development-orange)]()
[![Live Demo](https://img.shields.io/badge/demo-coming%20soon-lightgrey)]()
[![License](https://img.shields.io/badge/license-proprietary-blue)]()

**[Live Demo](#) &nbsp;·&nbsp; [Demo Video](#) &nbsp;·&nbsp; [Screenshots](#screenshots) &nbsp;·&nbsp; [Contact for Licensing / Investment](#contact)**

</div>

---

> ⚠️ **This is a documentation-only repository.** It describes the product,
> architecture, and feature set of Flowzcrom for evaluators, partners, and
> investors. Source code is maintained in a private repository and is not
> included here. If you're interested in a technical deep-dive, a live
> walkthrough, or licensing/investment discussion, see [Contact](#contact).

---

## What is Flowzcrom?

Every engineering team eventually needs jobs that run on a schedule —
nightly reports, data syncs, cleanup tasks, health checks. Running those
reliably (with retries, visibility into failures, and alerting when
something silently breaks) is a solved problem in theory, but usually
means bolting together a cron daemon, a logging pipeline, and a paging
tool by hand.

**Flowzcrom is dedicated infrastructure for exactly this** — a hosted (or
self-hosted) platform where you define a scheduled task once and get
guaranteed execution, full run history, failure alerting, dependency
chains between tasks, and public status pages, without stitching together
your own tooling.

---

## Core capabilities

- **Reliable scheduled execution** — cron-based scheduling with guaranteed
  dispatch (a transactional outbox pattern ensures a task's state change
  and its execution trigger are never split by a crash) and horizontally
  scalable workers.
- **Multiple execution strategies** — HTTP endpoint pings, serverless
  function invocation, and real sandboxed script execution (bash / Python
  / Node), each independently timeout-bounded.
- **Custom response assertions** — fail a job based on response body
  content or specific conditions, not just a non-2xx status code — a
  frequently-requested capability this platform's own competitor research
  found missing from most alternatives.
- **Task dependency chains** — run task B only after task A succeeds (or
  on a specific outcome), with cycle detection, so simple pipelines don't
  need a separate workflow engine bolted on.
- **Heartbeat / passive monitoring** — a task type for monitoring
  processes that ping *in* on a schedule (rather than being triggered),
  with automatic overdue detection.
- **Execution replay** — re-run a past failed execution against a task's
  current configuration.
- **Outbound webhooks** — HMAC-signed delivery with full delivery history,
  so other systems can react to task events in real time.
- **Public status pages** — a shareable, no-login-required page showing
  uptime for a chosen set of tasks, with deliberately minimal data
  exposure (names and computed uptime only — never internal
  configuration).
- **AI-assisted failure diagnosis** — plain-English root-cause suggestions
  for failed executions, generated on top of a real deterministic
  rule-engine analysis. AI is an enhancement layer, not a dependency —
  every diagnosis works correctly with no AI provider configured.
- **Self-healing fallback URLs** — automatic failover to a backup target
  when a primary execution endpoint is consistently unreachable.
- **Team accounts & RBAC** — organization-level roles (Owner / Admin /
  Member / Viewer) enforced server-side on every action, seat-limited
  invitations, and safe ownership transfer.
- **Full activity & audit logging** — a customer-facing activity log for
  every team action, separate from platform-level administrative audit
  logging.
- **API access with per-plan rate limits** — a full external API with its
  own authentication path, live plan-based rate limiting (no caching
  lag after a plan change), and IP allowlisting for API keys.
- **Real-time dashboard** — live execution status and notifications
  pushed to the UI as jobs run, not polled.
- **Billing & plan enforcement** — Stripe-backed subscriptions with real,
  server-enforced task and rate limits per plan.
- **Full admin console** — cross-organization oversight, subscription
  management with a mandatory audit trail, system health alerts, and
  account-level suspension independent of billing status.

---

## Why it's different

| | Flowzcrom | Typical cron-as-a-service |
|---|---|---|
| **Failure detection** | Custom response assertions (fail on body content, not just status code) | Usually status-code-only |
| **Workflow support** | Native task dependency chains with cycle detection | Usually single, independent jobs only |
| **AI tooling** | AI-assisted diagnosis with a real deterministic fallback, never a hard dependency | Rare, or a hard dependency when offered |
| **Transparency** | Public, shareable status pages with minimal data exposure | Often absent or paywalled |
| **Execution model** | HTTP, serverless, real sandboxed scripts, and heartbeat/passive monitoring, all in one platform | Usually one execution style only |

---

## Architecture (high level)

Flowzcrom is built as a set of independently deployable services around a
durable, event-driven execution pipeline:

```
                     ┌────────────────────┐
                     │       Frontend           │   Dashboard, admin console,
                     │   (Next.js)                │   public status pages
                     └─────────┬──────────┘
                                  │
        ┌─────────────────────────┴─────────────────────────┐
        │                                                       │
┌───────▼────────┐                                  ┌───────────▼───────────┐
│  Auth Service     │                                  │    Core Service              │
│  (identity,         │                                  │    (tasks, scheduling,         │
│   sessions,          │                                  │    billing, admin,               │
│   admin auth)         │                                 │    real-time updates,             │
└────────────────┘                                  │    webhooks, outbox relay)        │
                                                       └───────────┬───────────┘
                                                                     │
                                                     ┌────────────────▼────────────────┐
                                                     │   Durable event stream               │
                                                     │   (transactional outbox → stream,      │
                                                     │    abstracted behind an internal        │
                                                     │    interface for future swap-out)         │
                                                     └────────────────┬────────────────┘
                                                                     │
                                                     ┌────────────────▼────────────────┐
                                                     │   Horizontally scalable worker         │
                                                     │   pool — executes jobs, handles          │
                                                     │   retries, dead-lettering, and             │
                                                     │   crash recovery                            │
                                                     └───────────────────────────────┘
```

**Key architectural decisions:**

- **Transactional outbox pattern** — a task's state change and its
  execution trigger are written in the same database transaction, so a
  crash between "saved" and "queued" can never silently lose a job.
- **An abstracted event-bus interface** — application code talks to a
  stable internal interface rather than a specific message broker
  directly, so the underlying transport can be swapped as scale demands
  without touching business logic.
- **Idempotent execution + dead-lettering** — every job execution carries
  an idempotency key, and jobs that exhaust retries land in a dedicated
  dead-letter stream for inspection rather than disappearing.
- **Multi-tenant from day one** — every core data model is
  organization-scoped, with role-based access enforced server-side, not
  just hidden in the UI.
- **Stateless, horizontally scalable services** — no sticky sessions
  required; real-time updates are backed by a shared adapter so any
  service instance can serve any client.
- **Queue-lag-based autoscaling** — the worker pool scales based on actual
  backlog depth rather than CPU alone, so capacity tracks real demand.
- **AI as an enhancement layer, never a dependency** — AI-assisted
  features compute a real, independently useful result first and add an
  AI-generated explanation on top; every one keeps working with no AI
  provider configured.

*(This section is intentionally high level. Detailed service boundaries,
schemas, and infrastructure manifests are part of the private codebase.)*

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router), TypeScript |
| API services | Node.js, Express, TypeScript |
| Execution workers | Python (horizontally scalable, sandboxed execution) |
| AI-assisted diagnosis | LLM API, with a deterministic rule-engine fallback |
| Database | PostgreSQL (Prisma ORM), connection pooling |
| Event streaming | Redis Streams (abstracted behind an internal interface) |
| Real-time updates | WebSockets (Socket.io), shared adapter for multi-instance deployments |
| Billing | Stripe |
| Infrastructure | Docker, Docker Compose, Kubernetes, KEDA autoscaling |
| Testing | Vitest (unit), Pytest (worker), Playwright (end-to-end) |

---

## Security posture

A full internal security review has been performed covering authentication
paths (both dashboard session auth and API key auth), role-based access
enforcement, sandboxed script execution, webhook signing, and
administrative privilege boundaries — including a real privilege-
escalation issue found and fixed during review. Findings were triaged by
severity and remediated, with the review process repeated on an ongoing
basis as the product evolves.

Detailed vulnerability write-ups, including specifics of the sandboxed
script execution model, are intentionally not published in this public
repository. A summary is available on request as part of technical due
diligence.

---

## Project status

This is an actively developed, feature-complete product undergoing final
hardening ahead of public launch.

- [x] Core scheduling & execution pipeline (HTTP, serverless, script, heartbeat)
- [x] Task dependency chains & custom response assertions
- [x] Outbound webhooks & public status pages
- [x] AI-assisted failure diagnosis with deterministic fallback
- [x] Team accounts, RBAC, and activity logging
- [x] External API with per-plan rate limiting & IP allowlisting
- [x] Billing & plan enforcement
- [x] Full admin console
- [x] Automated test suite (unit + end-to-end) & CI
- [ ] SSO (SAML/OIDC) & SCIM — **on the roadmap**
- [ ] Public production deployment — **coming soon**
- [ ] Public demo video / walkthrough — **coming soon**

---

## Screenshots

> 📸 Screenshots coming soon. See [`screenshots/`](./screenshots) for the
> planned layout and the list of pages to capture.

<!--
Once available, embed them like:
![Dashboard](./screenshots/dashboard-overview.png)
-->

## Demo video

> 🎥 A walkthrough demo video will be linked here once recorded.
>
> [Watch the demo](#) *(link coming soon)*

## Live demo

> 🔗 A hosted live demo will be linked here once deployed.
>
> [Try Flowzcrom](#) *(link coming soon)*

---

## Contact

Flowzcrom is available for **licensing, acquisition, or investment**.
If you'd like a private code walkthrough, a live demo, or access to the
private repository under NDA, please reach out.

- **Email:** your-email@example.com
- **LinkedIn:** [your LinkedIn profile](#)
- **Website:** [your site](#)

---

<div align="center">
<sub>© 2026 Flowzcrom. All rights reserved. This repository contains product documentation only.</sub>
</div>
