# SimpleOS roadmap

Single source of implementation detail, safety gates and research evidence: [Secure Android TV plan](docs/plans/secure-android-tv-km2-plus-deluxe.md). **Local Qwen4 execution:** [AGENTS.md](AGENTS.md), [bounded task handover](docs/LOCAL-LLM-HANDOVER.md), and [evidence worklog](docs/WORKLOG.md). Task IDs E0/L0/L1/L2/F0/F1/F2 are defined in the handover; this roadmap tracks only milestone completion.

## Completed repository work

- [x] Inspect legacy code, current branches and open PRs.
- [x] Establish canonical secure Android TV plan and review XCPE / firmware evidence.
- [x] Retire old Kotlin custom player, TMDB, library-scanner sources/tests and obsolete player CI/build on the new-platform branch. Git history and unrelated PR #1 preserved.
- [x] Align README and roadmap with the **new** product; no replacement player.

## Next — non-destructive

- [ ] **E0:** local Qwen4 verifies intended branch/worktree, tools (JDK/Android SDK/Gradle), emulator availability and records actual results in docs/WORKLOG.md. No old player build exists on this branch.
- [ ] **V0:** Android TV x86_64 emulator available with working D-pad/Home and stable baseline snapshot; **not evidence of real USB/Wi-Fi/boot compatibility**.
- [ ] **G0:** read-only exact-unit build fingerprint, board revision, Wi-Fi identifier, bootloader/AVB state and redacted evidence. Do not publish device serials, MAC addresses, credentials or private images.
- [ ] **G0a:** verify exact-Deluxe OEM OTA/recovery provenance, XCPE component removal and signing trust; record actual security patch.
- [ ] Check for official *Deluxe-specific* post-November Wi-Fi repair and actual device Play Protect certification; no cross-model flashing.
- [ ] **G1:** create independent `launcher/` module (new package ID) and tests/CI. HOME, All Apps, D-pad, app manager, Settings, stores, optional Kodi; no INTERNET permission.
- [ ] **G1-storage:** verify normal USB/HDD mounting and file-manager/Kodi access on expendable test drives: FAT32, exFAT, NTFS, hotplug, safe eject and powered HDD.
- [ ] **G2:** inventory stock components and network traffic from isolated network; reversible privacy/launcher changes only.
- [ ] **G3:** diagnose Wi-Fi logs/firmware/driver/HAL and repair via trusted **model-matched** update if verified.

## Conditional — do not begin before safety gates

- [ ] **G4:** demonstrate *secure* custom boot plus exact-device recovery and maintenance path; otherwise stop firmware work and assess supported replacement hardware.
- [ ] **G5:** minimal AOSP bring-up and full Android app/USB/remote/network/media compatibility.
- [ ] **G6:** release security validation — trusted AVB, enforcing SELinux, inspected privileged components, verified XCPE remediation and signed updates.
- [ ] **G7:** user-approved hardware testing, documented rollback/recovery and release; no deployment without gates passing.

**Current status:** Plan and repository cleanup only. No new launcher build, ADB diagnosis, signed image verification, boot or flash has been performed.
