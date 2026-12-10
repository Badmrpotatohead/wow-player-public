# Completion Log — WOW Player (public)
Append entries here after every prompt ships. See CLAUDE.md for format.
---

## PROMPT #— (interactive) — Spotify Developer Policy 2027 prep
**Status:** ✅ Shipped
**Date:** 2026-12-10
**Commit:** see git log (branch spotify-policy-2027)
**Files changed:** netlify/functions/bpm.mjs, src/bpm-lookup.js, src/WOWPlayer.jsx, README.md, package.json, package-lock.json
**Notes:** Removed the GetSongBPM lookup step (weak accuracy, and it sent Spotify titles to a third party). Added a "Listen on Spotify" credit with a locally drawn QR code to the current song on the now-playing screen, for the new Developer Policy (effective 2027-01-07). The AI (Claude) tempo estimate is unchanged pending a decision. Old cached entries tagged "getsongbpm" still display and refresh. QR code checked visually in a preview page; not scanned with a phone.
