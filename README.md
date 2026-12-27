# instabox-keepalive — RETIRED

**No keep-alive automation runs from this repository anymore** (as of 2026-12-27 per HK).

- `.github/workflows/keepalive.yml` was removed; the workflow had been disabled
  (`disabled_manually`) before deletion. Last run: 2026-12-27T03:36:43Z.
- Local backup of the last workflow: `Documents\Default Project\keepalive.yml.disabled-backup`.
- Root cause of the repeated InstaBox abuse locks was **inside the sandbox**, not
  this repo: systemd service `instabox-keepalive.service` running
  `/data/home/.config/instabox-keepalive/lease.sh`. See
  `Documents\Default Project\cleanup-instabox-keepalive.sh` for the in-box cleanup.
- Do NOT re-enable any auto-resume / keep-alive on the free plan: InstaBox's
  Terms 2(e)(ii) abuse check locks the sandbox for 24 h on repeated keep-alive.
