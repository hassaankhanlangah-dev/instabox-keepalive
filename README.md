# instabox-keepalive

A GitHub Actions workflow that keeps the InstaBox machine **agentic-beast** running
despite the free plan's runtime cap — no manual pausing/resuming ever again.

## The problem

On the InstaBox **free** plan each run is capped (120 minutes, growing with use up to
480). When the cap is reached the box pauses itself, and runtime pauses carry a
**cooldown** that grows with back-to-back pauses (5–20 min → 60–75 min → 120–135 min).

## The trick

A **user pause** (`instabox suspend`) + **resume** (`instabox resume`):

- ends the run **without** a cooldown,
- **resets** the consecutive-pause counter,
- restarts both timers (idle auto-pause + max-run),
- preserves memory and processes.

This workflow does exactly that every **90 minutes**, so the machine never
accumulates long cooldowns — effectively unlimited runtime, for free.

## How it works

- `schedule` with two cron entries that alternate to give an exact 90-minute
  interval (00:00, 01:30, 03:00, 04:30, ... UTC).
- Each run installs the instabox CLI on GitHub's free runner, then suspends and
  resumes the machine. Public repo ⇒ unlimited Actions minutes (a run costs ~1 min).
- Authenticates with the `INSTABOX_API_KEY` repository secret (an `ibk_...` key).
  The key never appears in the code or logs.
- Verifies the final state is `running`; fails the run otherwise.
- Manual trigger anytime: **Actions → InstaBox keep-alive → Run workflow**.

## Change the interval

Edit the two `cron` lines in `.github/workflows/keepalive.yml`. Keep the interval
**under the current max-run cap** (120 min on the free plan) so the box never hits
a runtime pause. For a simpler every-60-minutes schedule, use one entry:
`- cron: "0 * * * *"`.

## Setup recap

1. Repository secret `INSTABOX_API_KEY` = an InstaBox API key with
   `machines:read` + `machines:write` scopes (created via `instabox keys create`
   or the dashboard sidebar → API keys).
2. That's it — the schedule starts working on the next cron tick.
