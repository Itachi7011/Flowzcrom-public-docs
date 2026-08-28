# Demo

This folder is a placeholder for demo assets. Recommended approach:

- **Don't commit video files here** (GitHub isn't a great video host, and
  large files bloat the repo). Instead:
  1. Upload the demo video to YouTube (unlisted or public) or Loom.
  2. Replace the placeholder links in the main [`README.md`](../README.md)
     under **Demo video** and **Live demo** with the real URLs.
  3. Optionally drop a static thumbnail image here (`demo-thumbnail.png`)
     and link it to the video in the README, e.g.:

     ```md
     [![Watch the demo](./demo/demo-thumbnail.png)](https://youtu.be/your-video-id)
     ```

## Suggested demo video structure (2–4 minutes)

1. **Hook (10s)** — the problem: scheduled jobs fail silently and nobody
   finds out until something downstream breaks. Show a task list.
2. **Create + run a task (30s)** — create a scheduled task with a custom
   response assertion, then watch it execute live with real-time status
   updates on the dashboard.
3. **Reliability walkthrough (40–50s)** — force a failure, show the
   execution land with a failure reason (assertion detail, not just a
   status code), then show the AI-assisted diagnosis alongside it.
4. **One differentiator (30–40s)** — pick your strongest one: a task
   dependency chain running end to end, or a public status page loading
   with zero login required.
5. **Team & API glance (20s)** — a quick pan across team/RBAC settings and
   an API key with IP allowlisting, to signal enterprise-readiness.
6. **Close (10s)** — call to action: live demo link / contact for access.

Keep it screen-recording + voiceover, no slides — investors and technical
evaluators respond better to a real working product than a deck.
