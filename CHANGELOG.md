# Changelog

High-level release notes. Implementation-level detail (specific files,
line-by-line fixes, and internal configuration) is tracked in the private
repository.

## Latest — Enterprise feature buildout

- Added **team accounts and role-based access control** (Owner / Admin /
  Member / Viewer), with seat-limited invitations and safe ownership
  transfer, enforced server-side on every action.
- Added a **customer-facing activity log**, separate from platform-level
  administrative audit logging.
- Added **task dependency chains** — run one task after another completes
  with a specific outcome, with cycle detection.
- Added **custom response assertions** — fail a task based on response
  body content, not just HTTP status.
- Added **outbound webhooks** with HMAC-signed delivery and full delivery
  history.
- Added **public status pages** with deliberately minimal data exposure.
- Added **API key IP allowlisting** and **execution replay**.
- Fixed a real privilege-escalation issue in role management during this
  pass, and added a self-lockout guard so no one can change their own
  role.

## Earlier milestones

- **AI-assisted failure diagnosis** and **self-healing fallback URLs** —
  both gated to paid plans, with the AI feature backed by a real
  deterministic fallback so it never becomes a hard dependency.
- **Queue-lag-based autoscaling** for the execution worker pool, replacing
  simple CPU-based scaling.
- **External API** with its own authentication path, live plan-based rate
  limiting, and hashed-at-rest API keys.
- **Account-level suspension**, independent of billing/subscription state.
- **Heartbeat / passive monitoring** task type with overdue detection.
- **Real sandboxed script execution** (bash / Python / Node) alongside
  HTTP and serverless-function execution strategies.
- **Core platform** — reliable scheduled execution via a transactional
  outbox pattern, idempotent job processing, dead-lettering, real-time
  dashboard updates, billing & plan enforcement, and a full admin console.
