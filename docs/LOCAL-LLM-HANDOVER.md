# Local Qwen4 / Strata handover — SimpleOS

**Purpose:** A self-contained execution brief for a local coding LLM. **Read [../AGENTS.md](../AGENTS.md) first**. Keep this file as the small-task queue, not another research report. The detailed threat model, sources, firmware diagram and gates remain in [plans/secure-android-tv-km2-plus-deluxe.md](plans/secure-android-tv-km2-plus-deluxe.md). Record actual work in [WORKLOG.md](WORKLOG.md); milestone checkboxes live in [../ROADMAP.md](../ROADMAP.md).

**Last prepared:** 11 December 2026. Every fact about the branch, tools and firmware below is a snapshot; inspect the repository and machine again before relying on it.

## 1. Exact project and boundaries

- GitHub: `dannykeat/Simple-Media-Centre`.
- Current intended branch: `plan/secure-android-tv-km2-deluxe` (**draft PR #2**, not merged). Preserve `main` and the unrelated legacy media-library PR #1. Do not overwrite local work or automatically switch branches if `git status` is dirty.
- On this branch, the prior custom player, TMDB, Media3, Gradle app setup and CI are **removed**; current tree contains README, ROADMAP, .gitignore, the canonical research plan and these agent docs. **Do not try to build the old app or resurrect it.**
- Objective: **small native Android TV launcher** + normal Android applications/permissions/stores/USB/HDD; **Kodi optional**, not a media player we're developing. Eventually a minimal AOSP-based OS **only if** exact-unit trust, secure boot and recovery can be established.
- Device: **MECOOL KM2 Plus Deluxe**, not KM2 Plus. After a forced November 2026 firmware reset the user's Wi-Fi fails; actual PCB/kernel/driver/build, malware status and repair not verified. **Do not install** a purported fix or an ordinary KM2 Plus image.
- Security: November XCPE/Videostrong campaign is real, but model presence **does not prove** this device is infected. Stock cleanup and custom AOSP trust require direct evidence; no automatic "malware-free" claim.

## 2. First-session startup checklist (read-only)

Inspect before changing anything. Commands below are examples for **PowerShell on Windows**; run those appropriate to your environment, capture **short outputs** in the worklog and never pretend to have executed a command.

```powershell
git status --short
git branch --show-current
git log -1 --oneline
git remote -v
git ls-files
# Check README.md, ROADMAP.md, AGENTS.md, this handover and the relevant plan section.
where.exe adb
where.exe java
where.exe gradle
# Android SDK may be provided by ANDROID_HOME or ANDROID_SDK_ROOT.
$env:ANDROID_HOME
$env:ANDROID_SDK_ROOT
```

If the local checkout is `main` with legacy sources, or the branch has uncommitted edits, **don't reset/clean/stash/checkout blindly**. Document the mismatch and either work on a safe independent note-only task or ask for a clean worktree/branch.

Emulator checks **only when Android SDK is already installed**:

```powershell
& "$env:ANDROID_HOME\emulator\emulator.exe" -accel-check
& "$env:ANDROID_HOME\emulator\emulator.exe" -list-avds
adb devices -l
```

If `ANDROID_HOME` is empty, locate Android Studio/SDK using documented machine settings rather than assume a path. **No Gradle wrapper or Android source currently exists on this project branch**; until you create a new `launcher/` skeleton, `gradle test lint assembleDebug` is **not an applicable validation command**. Do not mark it failed or passed. When you introduce a build, pin Android Gradle Plugin, Kotlin, SDK and Gradle versions **from verified compatible toolchain evidence** and provide a reproducible build path. Avoid introducing speculative dependencies.

### Available development targets

1. **Android TV emulator (preferred first):** native Android launcher behavior, D-pad focus, All Apps, Settings, installation, store compatibility and synthetic file picking. Use an x86_64 image on Windows hardware acceleration if available. Emulator has no real physical USB controller; virtual storage tests **cannot** validate USB/HDD drivers.
2. **Cuttlefish (later, Linux + KVM):** general AOSP image and framework/security tests, not Realtek Wi-Fi, MECOOL bootloader or proprietary video/USB hardware.
3. **Real device (later, isolated):** only place to confirm firmware boot chain, WLAN hardware, physical HDD power/filesystem behavior and hardware media. **No device writes** without documented G4 plus approval.
4. **Offline static analysis (separate sandbox):** legitimate downloaded firmware partitions and signed OTA metadata, exact-hardware cross-checking, hash manifests, privileged service comparison. Store **no firmware binaries, secrets or unredacted dumps in Git**.

## 3. Task board — one bounded item per Qwen session

Each task below is independently reportable; **do not start several and leave multiple half-complete**. Choose the first unblocked item, not the most exciting. Status at preparation is **Not started / Unverified** for all.

### E0 — confirm checkout/toolchain; create evidence baseline (very small, safest first)

**Preconditions:** access to repo and local shell. **Files:** usually only `docs/WORKLOG.md`, no code. **Steps:**
1. Inspect branch/status/current tracked tree, test tooling, Android SDK, JDK, Gradle, AVD availability; record only versions and relevant errors.
2. Confirm legacy app is absent **on the working branch** and PR #1 remains unrelated; preserve any worktree changes.
3. Record the next safe L0 or F0 target and prerequisites.

**Acceptance:** dated, concise evidence and command outputs/summaries in WORKLOG; no device/network writes, no invented installed tool versions. **Validation:** inspections performed or labelled Blocked/Unverified.

### L0 — bootstrap **independent** HOME launcher + local build (small, no hardware)

**Depends:** E0; Android SDK/JDK if building. **Permitted paths:** `launcher/`, minimal Gradle root settings/build files, launcher source/resources/tests, optional CI **only once a build actually works**, WORKLOG/ROADMAP. No changes to `main` or old media player.

**Implementation:** minimal Android/Kotlin app with its own package ID (e.g. `org.simpleos.launcher`), MAIN + HOME + DEFAULT intents for a true Home candidate; use TV-safe UI and explicit D-pad focus; tiles for **All Apps**, **Settings**, **Store**, **Files/USB** (uninstalled actions show a clear fallback). Avoid `INTERNET`, advertising ID, analytics, root or system permissions. Use ordinary Android intents and handle `ActivityNotFoundException` gracefully. Preserve ability to return to installed stock Home in emulator; don't disable it.

**Acceptance:**
- Debug build installs on x86_64 Android TV AVD; app can be selected as Home and resumed with Home key.
- D-pad and keyboard move visible focus predictably; Settings opens or displays a clear non-crashing fallback.
- Manifest **does not request INTERNET**; no unwanted services/auto-start.
- Test the basic fallback/state as feasible, document emulator/image version and build command.
- `lint` and smallest focused test executed where available; **report blocked** if SDK/AVD not accessible.

**Stop:** scope creep into player/TMDB/Kodi fork/custom PackageInstaller/AppStore; never override original Home without an escape path.

### L1 — All Apps + reliable remote navigation (small, after L0)

**Depends:** L0 working. Enumerate launchable installed user/system apps correctly respecting Android package visibility and both LAUNCHER / LEANBACK_LAUNCHER entry points; open by launch intent; show label/icon and neutral empty state. Return from opened app without losing D-pad focus; apps without TV remote support are still visible, with mouse/keyboard fallback. No broad privileged package scanning or unrestricted queries unless justified by modern Android APIs and tests.

**Acceptance:** at least one TV app and one phone-oriented app appear/launch in emulator, Settings remains reachable, Back/Home and focus restore after return. Automated focused tests + user visual-check checklist.

### L2 — Stores, app management and Files/USB shortcuts (small, after L1)

Use existing F-Droid first, optionally Aurora anonymous (may fail; record why), and an independently sourced file manager. **Do not build a store, downloader, custom APK installer or silent install service.** Route to Android package install/uninstall and App Info flows with user confirmation. When store/file manager isn't installed, show actionable, harmless instructions; never send users to random APK mirrors.

**Acceptance:** on compatible emulator, installing/updating/uninstalling a signed test app uses Android's standard prompts; F-Droid works without account if network is provided; Home shows store/files icons; no credentials in repo. Note emulator Play/GMS limits. **Real USB FAT32/exFAT/NTFS remains Unverified** until physical tests.

### F0 — official **Deluxe** OTA inventory (very small, offline/research)

**Independent of launcher.** Research only **exact-model** MECOOL OTA metadata and availability. Record publisher URL, checked date, model/board/build fingerprint, update version, publication date vs image build date, signer info *if verifiable*, and file hashes *only when bytes actually downloaded*. **Do not claim a file hash or safety from an undownloaded webpage.**

**Acceptance:** short evidence table in WORKLOG or a linked sanitized `docs/hardware/` file, sources and unresolved version/board identity. Explicitly distinguish any ordinary KM2 Plus `YYC/HP4414` image from Deluxe. **No downloads required** to complete inventory; OTA extraction is separate task.

### F1 — device read-only diagnostic packet (blocked until box/ADB available)

**Preconditions:** user authorises connection, device isolated from household LAN, trusted Android Platform Tools available. Get consent before changes to Android developer settings or network configuration. **Read only**: `adb devices`, `adb shell getprop ro.build.fingerprint`, `adb shell getprop ro.build.version.security_patch`, `adb shell getprop ro.boot.verifiedbootstate`, `adb shell uname -a`, `adb shell cat /proc/partitions`, `adb shell dumpsys wifi`, `adb shell pm list packages -f`; add bus/driver/log commands only if available and safe. Never enable root, change partitions or disable boot verification.

**Acceptance:** **redacted** unit build/kernel/board/driver/HAL/Wi-Fi failure mode with exact commands, what succeeded/failed and an **unverified** security/boot/recovery status where data is missing. Avoid publishing serial/MAC/SSID, tokens, private system identifiers or entire logcat. No firmware writes, no claim Wi-Fi fixed.

### F2 — compare signed firmware **offline**, only after trustworthy matching artifacts exist

**Depends:** F0 and exact matching evidence; no need to perform on physical box. Use isolated/sandboxed, pinned unpacking tools. Confirm OTA partition manifest and update target; compare only legitimate copies for **same board revision**. Focus on `boot`, `vendor_dlkm`, `odm_dlkm`, `vendor`, `odm`, Wi-Fi radio blobs, HAL, DTB, `/oem` if present, system privileged APKs and XCPE persistence paths. Record hashes/differences and **hypotheses**, not executable malware or private dumps.

**Acceptance:** source/target/version/hashes/unknowns, relevant changed modules/configs and a testable Wi-Fi root-cause theory. No automatic driver graft, firmware merge or flashing; no claim XCPE fully absent based solely on APK search.

### G4 — custom ROM go/no-go (research decision, no flash)

**Depends:** F1 + verified model-matched restore procedure and secure custom boot evidence. Check whether owner-controlled verified keys/boot, SELinux enforcing, supported media/HAL/USB/Wi-Fi and maintainable signed updates are viable. If not, mark firmware **Blocked / No-go** rather than downgrading security. **AOSP/Cuttlefish success is not hardware evidence**.

**Acceptance:** explicit PASS/FAIL/Blocked with references and restoration proof; the first persistent flash remains a **separately authorised action**, not part of this task.

## 4. How Qwen writes its own notes

**Single canonical ongoing log:** [WORKLOG.md](WORKLOG.md). Keep entries compact and evidence-based:
- Date and **Task ID**; branch + HEAD hash (not a secret), files changed and status.
- **Observed** facts with test command/output summary or source link; separately label **hypothesis** and **unknown**.
- **Validation:** Passed / Failed / Blocked / Unverified for each applicable test. Explicitly say *not run* when true.
- Risks and **smallest next step**. Never state that hardware/firmware/security is validated by an emulator test.
- If a result makes a documented assumption obsolete, update the **canonical plan** once, link the new evidence, and remove/consolidate stale status notes. Check off ROADMAP only after completed verified outcomes.
- Avoid temporary conversation transcripts, huge command dumps, duplicates, or a Markdown file for every attempted test. For lengthy sanitized data that must be kept, add **one scoped artifact under docs/hardware/** and link it from WORKLOG. Raw firmware images/logs belong outside Git.
- Do not rely on memory/context from the last session. A new agent should be able to read AGENTS + this handover + WORKLOG and resume.

## 5. Model efficiency / anti-loop checklist

- Work on **one** task ID, read only necessary files, run one narrow reproduction, make one small verified patch, stop at the first meaningful blocker. No hours of repetitive internet searching or escalating scope because the device isn't connected.
- Each attempted fix needs **what failed, why current code causes it, the change, then a rerun**. If unable to reproduce, document and move to another safe task.
- Never invent Android APIs/Gradle dependencies/driver symbols, or assume SDK tool versions. If a tool's compatibility is uncertain, inspect local versions or authoritative docs before coding.
- Don't generate a complete Android ROM or vendor kernel in one prompt. Don't fork Kodi. Don't attempt to defeat bootloader or DRM protections.
- If a feature depends on exact-hardware access, create a **pure-framework/mock test** only if it meaningfully exercises a real application behavior; mocks aren't hardware evidence.

## 6. Completion / handback format (use verbatim field names)

```text
Task ID:
Outcome (completed/partial/blocked):
Branch and HEAD:
Files changed:
What changed and why:
Evidence / reproduction:
Validation — Passed:
Validation — Failed:
Validation — Blocked:
Validation — Unverified:
Risk / residual unknowns:
Local-only vs committed/pushed:
Next smallest action:
User action required (if any):
```

**First suggested prompt to Qwen:** “Read AGENTS.md, docs/LOCAL-LLM-HANDOVER.md, ROADMAP.md and the relevant sections of the canonical plan. Perform E0 only: inspect repository/branch, local Android SDK/Gradle/emulator toolchain and existing work, then update docs/WORKLOG.md with actual evidence and statuses. Do not modify device firmware, delete any work, or start L0 until E0 is recorded. Report in the required handback format.”
