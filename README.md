# instabox-keepalive

A GitHub Actions workflow that keeps the InstaBox machine **agentic-beast** running
despite the free plan's runtime cap — no manual pausing/resuming ever again.

## The problem

On the InstaBox **free** plan two timers can pause the box:

- **Runtime cap**: each run is capped (120 minutes, growing with use up to 480).
  Runtime pauses carry a **cooldown** that grows with back-to-back pauses
  (5–20 min → 60–75 min → 120–135 min).
- **Idle auto-pause**: fixed at **30 minutes** of inactivity on the free plan
  (no agent working, no terminal use, little CPU) — this one cannot be changed
  on the free plan.

## The trick

A **user pause** (`instabox suspend`) + **resume** (`instabox resume`):

- ends the run **without** a cooldown and **resets** the consecutive-pause counter,
- restarts **both** timers (idle auto-pause + max-run),
- preserves memory and processes.

This workflow does exactly that every **15 minutes** — safely under the 30-minute
idle pause — so the machine never sits idle-paused and never accumulates long
cooldowns. Effectively unlimited runtime, for free.

## How it works

- `schedule` with a single cron `*/15 * * * *` — every 15 minutes.
- Each run installs the instabox CLI on GitHub's free runner, then suspends and
  resumes the machine. Public repo ⇒ unlimited Actions minutes (a run costs ~25 s).
- Authenticates with the `INSTABOX_API_KEY` repository secret (an `ibk_...` key).
  The key never appears in the code or logs.
- Verifies the final state is `running`; fails the run otherwise.
- Manual trigger anytime: **Actions → InstaBox keep-alive → Run workflow**.

## Change the interval

Edit the `cron` line in `.github/workflows/keepalive.yml`. Keep the interval
**under the idle auto-pause** (30 min on the free plan) so the box never sits
idle-paused between cycles, and under the max-run cap (120–480 min) so it never
hits a runtime pause. Every 15–25 minutes is a good range.

## Setup recap

1. Repository secret `INSTABOX_API_KEY` = an InstaBox API key with
   `machines:read` + `machines:write` scopes (created via `instabox keys create`
   or the dashboard sidebar → API keys).
2. That's it — the schedule starts working on the next cron tick.

> Note: newly pushed schedules can take a few hours before GitHub's scheduler
> starts firing them reliably (known GitHub behavior). The manual
> "Run workflow" button works immediately.
