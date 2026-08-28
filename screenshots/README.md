# Screenshots

This folder is where product screenshots go once captured. Add images here
(PNG or JPG, 1400px+ wide recommended) and reference them from the main
[`README.md`](../README.md) using:

```md
![Dashboard overview](./screenshots/dashboard-overview.png)
```

Suggested filenames match the page names below — keep them consistent so
the README embeds stay tidy.

## Pages worth capturing

Pick the strongest 6–10 for the README itself; keep the rest here for a
future "full gallery" section or for investor/demo decks.

**Marketing / public**
- `landing-page.png` — the public marketing homepage
- `features.png` — the features page
- `pricing.png` — the pricing page
- `status-page.png` — a public status page (`/status/[slug]`) — your best "wow, this is real" screenshot for outsiders
- `live-outages.png` — the live outages/status page

**Core product (most important — lead with these)**
- `signup.png` / `login.png` — auth screens
- `dashboard-overview.png` — main dashboard
- `my-jobs.png` — the task list view (full CRUD)
- `job-detail-execution-history.png` — a single task's execution history
- `create-task-modal.png` — the task creation flow, showing schedule + assertions config
- `notifications-realtime.png` — the live notifications panel

**Enterprise / differentiator features**
- `task-dependencies.png` — a dependency chain configuration view
- `custom-assertions.png` — the custom response assertion builder
- `webhooks.png` — outbound webhook configuration + delivery history
- `heartbeat-monitoring.png` — a heartbeat/passive-monitoring task
- `execution-replay.png` — the execution replay action
- `ai-failure-diagnosis.png` — a failed execution with the AI-generated diagnosis shown alongside the deterministic root cause

**Team & API**
- `team-management.png` — the team/RBAC page
- `activity-log.png` — the customer-facing activity log
- `api-keys.png` — API key management with IP allowlisting
- `billing.png` — the billing/plan page

**Admin console** (use fake/seeded data only — never real customer data)
- `admin-dashboard.png` — admin overview
- `admin-analytics.png` — cross-org analytics
- `admin-organizations.png` — organization oversight (suspend/unsuspend)
- `admin-subscriptions.png` — subscription grant tool
- `admin-audit-logs.png` — platform audit log
- `admin-notifications.png` — system health alerts feed

**Nice-to-have**
- `mobile-dashboard.png` — dashboard on a mobile viewport

## Before you capture

- Use **seeded/demo data only** — no real endpoint URLs, API keys, or
  organization/customer names.
- Blur or replace anything that looks like a real secret (tokens, webhook
  signing secrets, internal hostnames) even if it's fake — reviewers
  shouldn't have to guess whether it's real.
- Keep browser chrome out of the shot (or use a consistent, clean frame) so
  screenshots feel like product shots, not raw dev-environment captures.
