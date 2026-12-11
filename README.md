# SimpleOS — minimal, secure Android TV research project

**Target:** MECOOL KM2 Plus **Deluxe** (the ordinary KM2 Plus is a different device).  
**State:** research and feasibility plan; **no installable launcher or custom firmware yet**.

## Goal

A lightweight, ad-free, privacy-conscious **general-purpose Android TV** environment: normal Android apps, settings, install/update/uninstall, usable app stores without a compulsory sign-in, ordinary USB flash/HDD support and a remote-friendly launcher. **Kodi is an optional installed media-centre application** rather than something we reimplement.

We have abandoned the previous custom player, TMDB scraper, media scanning and playback stack. The sources, Android-specific Gradle build and obsolete CI were retired on this project branch. The code remains available in Git history and the unrelated legacy draft PR #1; it is **not part of the new architecture**.

## Delivery strategy

1. **Read-only device security/firmware inventory**: exact build/board/radio, Wi-Fi fault, recovery options, OEM remediation and XCPE risk; work on an isolated network.
2. **Independent `launcher/` Android project**: HOME/All Apps/Settings/Store/Files, D-pad/keyboard support, no ads, no INTERNET permission. Do not disable the stock launcher until recovery is validated.
3. **Use existing apps**: Kodi, reputable file manager, F-Droid; test Aurora Store anonymous mode separately. Play Store/GMS on a custom firmware requires legitimate licensing and device compatibility.
4. **Determine if safe custom firmware is feasible**: verified owner-controlled boot, device-specific restore, maintainable GPU/video/Wi-Fi/HDMI/USB support, SELinux and updates. **No flashing or irreversible changes** before these gates pass.

The November 2026 XCPE compromise and subsequent firmware updates are reasons to investigate the device; a custom launcher **cannot** make a compromised stock OS clean. Wi-Fi loss after update is reported but its actual root cause on this unit is not proven.

**Canonical plan and research sources:** [Secure Android TV — KM2 Plus Deluxe](docs/plans/secure-android-tv-km2-plus-deluxe.md)  
**Execution milestones:** [ROADMAP.md](ROADMAP.md)  
**Local Qwen4 / Strata start here:** [AGENTS.md](AGENTS.md) → [Local LLM handover and bounded tasks](docs/LOCAL-LLM-HANDOVER.md) → [Implementation worklog](docs/WORKLOG.md). The agent is expected to write its own concise evidence/notes to that worklog, update ROADMAP only when gates actually pass, and preserve the canonical plan.  

This branch intentionally has **no Android build/test workflow** until a new launcher is implemented. Build, hardware and security gates are unverified unless explicitly recorded otherwise.
