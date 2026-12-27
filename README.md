# instabox-keepalive

A GitHub Actions workflow that keeps the InstaBox machine **agentic-beast** running
despite the free plan's limits — no manual pausing/resuming.

## The problem

On the InstaBox **free** plan two timers can pause the box:

- **Idle auto-pause**: fixed at **30 minutes** of inactivity (no agent working, no
  terminal use, little CPU). It cannot be turned off on the free plan.
- **Runtime cap**: 120 minutes/run (grows with use up to 480). A runtime (`max_run`)
  pause triggers a **cooldown** that blocks all wake/resume (5–20 min, then 60–75 min,
  then 120–135 min back-to-back). This is why the machine sometimes "won't turn on".

## The fix

A **user pause** (`instabox suspend`) + **resume** (`instabox resume`):

- ends the run **without** a cooldown and **resets** the consecutive-pause counter,
- restarts **both** timers (idle auto-pause + max-run),
- preserves memory and processes — anything running on the box (and its
  instructions/state) survives every cycle.

## Cadence (per HK, 2026-12-27)

- **Every 5 minutes**: the workflow checks the machine. If it is paused or stopped it
  is resumed at once (waiting out any cooldown up to 2 h first).
- **Every 110 minutes (1 h 50 m)**: a full **resume + play** cycle — suspend + resume —
  so both timers reset well before the 30-min idle pause or the 120-min runtime cap
  can fire. The timestamp of the last cycle is tracked in the Actions cache
  (`.last-cycle`), so a delayed or missed GitHub run never loses the schedule —
  recovery is state-based, not cron-based.

## Long cooldowns / abuse locks

InstaBox can apply an abuse lock for repeated keep-alive on the free plan (e.g.
`cooldownReason: abuse_proxy`, ~24 h). The workflow does **not** sleep through long
cooldowns inside a job: it reports "waiting" and the next 5-minute run retries
automatically. If a lock seems wrong, appeal via **appeals@instabox.sh**.

## Notes

- Public repo ⇒ unlimited Actions minutes (a quick check costs ~25 s).
- Manual trigger anytime: **Actions → InstaBox keep-alive → Run workflow**.
- Auth: repository secret `INSTABOX_API_KEY` = an InstaBox API key with
  `machines:read` + `machines:write` scopes. The key never appears in code or logs.
