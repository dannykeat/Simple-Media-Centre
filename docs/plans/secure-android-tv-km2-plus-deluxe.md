# Secure Android TV platform — KM2 Plus Deluxe

**Status:** Approved direction, implementation NOT started  
**Last research review:** 10 December 2026  
**Device:** MECOOL KM2 Plus **Deluxe** (not ordinary KM2 Plus)  
**Application:** Kodi is the media centre/player. Do **not** build a competing player.  
**Platform name (working):** SimpleOS; minimal launcher in this repository  
**Safety principle:** no firmware writes until a recovery path and an authorised custom boot have both been demonstrated.

## Executive decision

Build an independent, open-source, ad-free TV launcher that starts Kodi and basic Android settings. In parallel, perform read-only hardware, firmware, malware and Wi-Fi research. A minimalist AOSP-derived firmware is the desired outcome, **conditional** on verified bootloader access, driver support, recovery and security properties. A visually clean launcher is **not** evidence that vendor malware has been removed.

Do **not** spend time expanding the existing Kotlin media library, TMDB integration or Media3 player for this project. Kodi handles library indexing, playback, codecs, SMB/NFS shares, subtitles, resume and media UI. Keep the existing app and draft PR #1 untouched until a separate decision about archival or repurposing.

**Why two tracks?** A launcher offers a usable ad-free experience without risking the device. True control of background telemetry, privileged components, boot-time persistence and firmware security requires replacing or independently validating the operating system.

## 1. Scope, user experience and threat model

### Functional acceptance criteria

- Boot or Home opens a small, remote-controlled, advertisement-free launcher: Kodi, Apps, Settings, Files/USB (optional), Network, Power (only supported actions).
- Kodi opens and is controllable entirely via the original D-pad remote; Back/Home reliably return to the launcher; fallback to Android Settings remains available.
- Local USB video and network shares work in Kodi without signing into Google, MECOOL or Netflix. No cloud account is required for local use.
- Optional additional apps can be explicitly installed; never preinstall Netflix, promotional stores or recommendation services.
- Settings remain accessible for Wi-Fi, Ethernet, Bluetooth/remote, time, sound, display, HDMI CEC, USB and app permissions.
- Correct 1080p/4K output, working audio, dynamic refresh where feasible, common codecs and subtitles; HDR, Dolby formats and licensed DRM are conditional on legitimate available vendor support and must be disclosed honestly if lost.
- Offline mode works with no unsolicited network traffic from launcher and no unexpected privileged network traffic from final OS. Network activity from Kodi is conditional on its explicit settings/add-ons and must be audited.
- Firmware upgrades, if developed, are signed, recoverable and not silently forced.

### Threat model and security boundaries

Threats include a compromised OEM system image or partition, privileged silent APK installer, hidden proxy/ad-fraud service, automatic vendor OTA or cloud management, third-party Kodi add-ons, vulnerable kernel/SoC components, exposed ADB, telemetry and malicious supply-chain binaries. An attacker may have OS/vendor privileges, so normal app-level cleaners and DNS blockers cannot fully establish trust.

Protect household network and private files, credentials, device integrity and media libraries. Keep the TV box on isolated LAN/VLAN for investigation. No production use on the main home network until a defensible risk decision.

Prioritise:
1. Auditable system components with minimal privileges; no unexplained persistent daemons.
2. Verified boot/signing where device permits a user-trusted key, SELinux enforcing, verified read-only partitions, protected release signing keys, filesystem encryption as supported, and security updates.
3. No routine root access, no ADB over network, no open debug ports, no generic default passwords.
4. Least privilege for launcher; no INTERNET permission, no analytics SDK, no account service.
5. Only official Kodi releases from verified official distribution channels; explicitly configure add-ons, automatic updates and remote control features.
6. Explicit retained proprietary components list: boot ROM, bootloader, trust zone/TEE, GPU/video/audio firmware, HDMI stack, Wi-Fi/BT firmware, and any other required blobs. Remaining vendor binaries are an **unverified trust boundary**, not certified clean merely because system packages were rebuilt.
7. Reproducible-enough builds, pinned sources, software bill of materials, provenance, documented hashes, security review and rollback.
8. Clear difference between ad removal, privacy reduction, malware removal and firmware chain-of-trust verification.

### Security evidence motivating project

Google Threat Intelligence Group published findings on the XCPE botnet on 2 Nov 2026, involving Videostrong OEM firmware. Synthient listed the model string **KM2PLUSDELUXE** among observed models, but this **does not prove this individual device is infected**. The specific box, firmware and persistent partitions require inspection before declaring any security outcome.

Do not rely on a factory reset, a malware-scanner result, a DNS block list, or a replacement launcher as proof of elimination of privileged persistence.

## 2. Repository baseline and development boundaries (10 Dec 2026)

Repository: https://github.com/dannykeat/Simple-Media-Centre

- **main**: ad9ba25d0e902328cb2c63b8363df34589a94574 at inspection.
- **feature/library-usability-playback** and draft **PR #1** exist; they are unrelated, preserve them.
- Existing **app/** is Kotlin, version 0.3.0, package **org.simplemediacentre**, Android SDK 23 minimum, target/compile 37. It currently provides local video scanning, MediaStore/SAF integration, optional TMDB metadata, and Media3 playback. **This code is not our new playback target.**
- Existing AndroidManifest declares INTERNET and LEANBACK_LAUNCHER; it is not a HOME launcher. Do not turn the full player app into a no-network launcher: its optional TMDB functionality legitimately uses networking.
- Existing CI runs **gradle test lint assembleDebug** on JDK 17, Gradle 9.6 and Android API 37; no repository Gradle wrapper at inspection.
- Existing **README.md** and **ROADMAP.md** describe the legacy media-app MVP. Do not overwrite them without a separately scoped migration. This document is the authoritative proposed secure-platform plan.
- There was no AGENTS.md or device-firmware code in the inspected tree.
- Keep firmware source/config in a future separate **firmware/** or **device/** subtree **only after** the first feasibility gate and licensing review. Store large dumps, secrets and proprietary vendor images outside Git.

**Recommended new code structure, if implementation proceeds:**
- **launcher/** — independent Android application, no INTERNET permission, package name separate from the existing app.
- **docs/plans/secure-android-tv-km2-plus-deluxe.md** — this source-of-truth plan.
- **docs/hardware/** — sanitized inventory, board/kernel/partition identification and known-good recovery instructions, added only after observations.
- **device/** — only when AOSP feasibility is proven; build manifests, device tree and source-controlled kernel configs.
- **scripts/** — small, non-destructive inventory/build automation, with explicit read-only defaults and documented prerequisites.

Do not add new media player abstractions, TMDB code, Kodi forks, services or broad dependency frameworks without evidence that they solve a real requirement.

## 3. Hardware and firmware evidence gathering — Stage 0 (mandatory)

Reported hardware from a published teardown of a KM2 Plus Deluxe sample:
- Amlogic S905X4-J, Mali G31; Wi-Fi 6.
- Skyworth HP44x / YYC device family (board revision must be independently checked).
- Eardatec 8852BER3BB wireless module, reported Realtek RTL8852BE family; do **not** assume every revision uses identical IDs, radio firmware or kernel module.
- Realtek RTL8211P Ethernet in reviewed sample.
- Published retail specifications: 4 GB RAM / 32 GB storage, HDMI/USB, Wi-Fi 6; verify specific unit.
- The reported 2026 November OTA build **C1.3.5_20261111** has been associated with factory reset and Wi-Fi failures. The actual build running on the box is **not captured here**.

### Required physical inspection

1. Record exact model label, serial only in private notes (not public Git), PCB/board revision if safely inspectable, original OS/OTA date and hardware configuration. Avoid opening the device unless needed and with power removed.
2. Record Android build fingerprint, security patch date, kernel version/config, bootloader state, verified-boot status, partition map, mounted partitions, PCIe/USB IDs and installed package inventory. Confirm diagnostic commands available on the retail firmware.
3. Identify whether Wi-Fi cannot toggle on, toggles but discovers no SSIDs, fails to authenticate, or disconnects. Test 2.4/5 GHz only on an isolated test network; collect logs and compare reboot.
4. Identify WLAN kernel driver/firmware filenames, **real PCI or bus ID**, Android Wi-Fi HAL variant, SELinux denials, MAC/calibration data availability, rfkill/power management and regulatory domain.
5. Determine recovery buttons, recovery/download mode, USB burn tool / Amlogic flashing mode, UART pads (if needed), eMMC boot partitions, A/B or non-A/B layout, dynamic partitions, AVB key enrollment availability and whether any documented external boot is possible.
6. Capture a **device-specific, checksummed restore path** and a **known-good original firmware image** from a trustworthy source before a single write. Back up device-specific calibration, MAC addresses and unique partitions by supported read-only procedures. Never share these in a public repository.
7. Investigate the MECOOL official corrective OTA and compare it with current firmware before attempting custom WLAN fixes.

### Read-only ADB starting point (only if ADB can be enabled safely)

Run from an isolated workstation using local USB ADB if available; never leave ADB listening on a household LAN. These examples are for **inventory**, not proof of safety or device compatibility:

    adb devices
    adb shell getprop ro.build.fingerprint
    adb shell getprop ro.build.version.release
    adb shell getprop ro.build.version.security_patch
    adb shell getprop ro.boot.verifiedbootstate
    adb shell getprop ro.boot.flash.locked
    adb shell uname -a
    adb shell cat /proc/cmdline
    adb shell cat /proc/partitions
    adb shell pm list packages -f
    adb shell dumpsys wifi

Where permitted, also capture read-only **dmesg**, **logcat**, **lspci**/**/sys/bus/pci/devices**, **/proc/modules**, **lsmod**, and existing Wi-Fi and SELinux logs. Some commands may be unavailable or restricted. Sanitise serials, MACs, tokens and Wi-Fi credentials before adding diagnostics to Git.

**Do not issue** fastboot flash, erase, unlock, AVB disable, root, vendor image replacement or bootloader commands at this stage.

**Gate G0 — PASS only when:** exact device variant, current firmware, basic Wi-Fi failure mode, boot state, relevant hardware IDs and a plausible recovery mechanism have been recorded. Otherwise **blocked**.

## 4. Stage 1 — Kodi-first minimal launcher (safe, usable first milestone)

Implement a new standalone HOME app **launcher/**, leaving the legacy **app/** untouched. Kotlin/Android SDK is suitable; keep dependencies minimal and source reviewable.

### Launcher specification

- One TV-safe screen, configurable 4–8 large tiles; default **Kodi**, **Apps**, **Settings**, **USB/Files** (if installed), **Network**, and **Power** (only supported actions).
- Reliable visible focus: D-pad UP/DOWN/LEFT/RIGHT, OK, Back/Home, focus restoration after returning from Kodi, keyboard fallback, accessibility labels and large-screen scaling.
- Launch verified installed package **org.xbmc.kodi** using standard PackageManager launch intent. Handle Kodi not installed with a neutral offline instruction; do not bundle unofficial Kodi builds.
- Standard Android Settings launch; no privileged access, root or assumptions about HOME permissions. Respect Android package visibility APIs.
- No launcher INTERNET permission, advertising ID, analytics, telemetry or background services; no recommendations or sponsored content.
- No dynamic online wallpapers, auto-updater, forced sign-in or silent install features. On AOSP build, optional configuration can be stored privately on-device with deterministic defaults.
- Optional Kodi auto-launch at boot **only after** proven Home/Back/Settings recovery; prefer home launcher at power-on initially.
- Do not overbuild: the launcher is a simple application switchboard, **not** a media database, Kodi skin, player or alternative Android framework.

### Kodi integration

- Official package: **org.xbmc.kodi**; source and binaries from https://kodi.tv/download/android/ or another official Kodi distribution channel.
- Kodi manages local media, video decoders, subtitles, artwork and network libraries. Configure USB permissions and local shares deliberately.
- Preserve network-off operation for offline media. Kodi add-ons, third-party repos, web interface and remote-control listeners are **off unless explicitly enabled**. Do not bundle third-party repositories or credentials.
- Verify Kodi behavior on the target Android build; Kodi can depend on device-specific MediaCodec/MediaDrm, audio passthrough and display refresh APIs. The project must report unsupported licensed features rather than bypass DRM.

### Launcher gates

**G1:** debug and release app builds, lint/tests, D-pad focus tests, Kodi launch/return, Settings recoverability, Home default selection, reboot behavior, zero INTERNET permission, no unexpected launcher network activity. Repeat on emulator and actual box with current stock firmware (isolated). On failure, restore original HOME preference; do not disable stock HOME.

## 5. Stage 2 — Audited stock Android and privacy controls (temporary bridge)

With the box kept on an isolated network:
- Baseline full installed package inventory, package signatures, permissions, startup services, OEM/vendor privileged apps, OTA components and persistent network destinations.
- Identify what happens when ads appear (launcher recommendations versus framework/app notifications). Install and test independent launcher before disabling any components.
- Disable only individually vetted unused apps via user-scope package manager where Android permits. Record exact package names, rationale, dependencies and the reverse enable command; one change at a time with cold-boot tests.
- Do not mass-remove APKs, rewrite /system or /vendor, deactivate Play Protect and security updates blindly, or delete vendor OTA while the only recovery route depends on it.
- Use guest network/VLAN and gateway DNS/traffic capture to baseline background connections; network policy should be measured, not a speculative all-Google block list.
- Do not present temporary app debloating as removal of embedded malware. If privileged compromise is suspected, prefer to keep the system segregated until a clean-boot result exists.

**G2:** no unwanted launcher ads, remote/Settings functional, documented reversible app changes, and realistic statement of residual firmware risk. No claim of completely removed surveillance until the firmware is independently validated.

## 6. Stage 3 — Restore Wi-Fi by evidence, not speculation

### Diagnose first

Collect:
- Wi-Fi on/off, SSID scans, auth association, DHCP results, logs before/after reboot.
- PCI/device ID and driver binding, module load/firmware errors, Wi-Fi HAL service status, firmware file version/checksum, SELinux AVCs and regulatory domain.
- Compare a known-good signed older release and corrected official OTA **offline by extraction/diff first**, without flashing.
- Determine whether the regression is in radio firmware, kernel driver/PCIe, Android vendor HAL/framework configuration or boot/device-tree power sequencing.

### Repair order

1. **Prefer** a correctly signed, model/revision-matched official Wi-Fi fix, if it exists and has acceptable security evidence.
2. Verify an isolated driver/firmware/configuration fix is actually possible on this kernel and boot state.
3. If firmware rebuild feasible, integrate a proven matched WLAN kernel driver, firmware and Wi-Fi HAL into SimpleOS and test there.
4. Upstream Linux Realtek **rtw89** is a useful reference, **not** drop-in Android driver code. Driver choice depends on actual chipset and kernel ABI; inspect license, source integrity, module signatures and Android HAL requirements.
5. Maintain Bluetooth coexistence, calibration/NVRAM, 2.4/5 GHz, WPA2/WPA3 as device supports, suspend/resume, MAC persistence and lawful radio regulatory configuration.

**G3:** after five cold boots and standby/resume tests on isolated network: Wi-Fi enables, scans, authenticates, obtains IP/DNS, sustains transfer, reconnects after AP restart; no relevant kernel errors. Compare Ethernet baseline. Failure leaves firmware work blocked, not assumed solved.

## 7. Stage 4 — Reverse-engineering and independent firmware feasibility

**Goal:** replace untrusted OEM system components with a minimal maintained Android platform, not indiscriminately reverse engineer every byte. Every RE effort needs a specific question and measurable outcome.

### Start with legally obtained artifacts and passive analysis

- Acquire exact-device legitimate factory and OTA images (current, known-good baseline and patched candidate where available). Record origin, integrity hashes, version, revision, signature and licensing.
- Offline unpack Amlogic image/update containers; identify GPT/dynamic super layout, boot/vendor_boot/dtbo/vbmeta, odm/oem/product/system/vendor partitions; inspect init rc, SELinux, app permissions, privileged APKs, kernel/DTB, Wi-Fi firmware/HAL and boot-chain metadata.
- Static audit for XCPE-like privileged packages, hidden installation code, autostart mechanisms and network endpoints. Use Google/Synthient indicators only as *leads*; absence of indicators does not certify cleanliness.
- Generate a documented inventory of proprietary components, their versions/licences/need and any alternatives.
- Seek OEM kernel source/GPL obligations, Amlogic platform and board sources, CodeLinaro/AOSP reference trees, Skyworth board support packages, community device trees and CoreELEC documentation.
- Do **not** publish proprietary binaries, unique partitions or credentials in this repository; keep a local hash manifest and sanitized results.

### Feasibility checks before any device write

1. **Boot authority:** Is bootloader unlock permitted? Is a user AVB key supported? Can signed third-party images boot without weakening persistent device integrity?
2. **Recovery:** Can a failed boot be restored using a trusted, reproducible method? Is this independently demonstrated on the exact unit, preferably on external media or a spare test unit?
3. **Vendor support:** Can display/GPU, remote IR/Bluetooth, Ethernet, Wi-Fi, audio, USB, HDMI CEC, suspend/wake and Kodi hardware decoding work with audited or replaceable vendor pieces?
4. **Security:** Is a locked, owner-verifiable chain of trust and enforcing SELinux attainable? If not, compare the actual threat tradeoff of an unlocked device versus the OEM build; do not describe 'unlocked and rootable' as inherently more secure.
5. **Upgradeability:** Can we maintain patch levels and sign/ship updates with versioned rollbacks and keys kept off the device/repo?
6. **Reproducibility:** Are all essential sources/components obtainable legally and version-pinned?

**G4 — STOP/GO:** do not begin a firmware flash without verified boot capability and tested recovery for the exact unit. If custom boot cannot be secured, continue the launcher/Kodi project and consider replacing the TV hardware rather than bypassing security blindly.

### Candidate platforms

**Preferred if G4 passes: Minimal AOSP** matching supported device kernel/vendor architecture. Device config, HALs, SELinux, partitions, signed boot and OTA must be validated. Select minimum services, Android settings/permissions, media components, and install official Kodi through a reviewable user-initiated route. Avoid making Google's licensed Play or DRM features assumed available.

**Research alternative: GSI** if current bootloader/partition/vendor compatibility permits it. A GSI is not a self-contained generic TV firmware and cannot fix an incompatible vendor/kernel Wi-Fi path by itself.

**Research alternative: CoreELEC / Kodi-focused Linux**, only if Android is not essential and an authenticated, recoverable boot path can be established. This could be simpler for a Kodi-only appliance but differs from the stated Android goal; this family has unresolved device-specific boot reports and should **not** be flashed based on model similarity.

**Fallback:** original Android + isolated network + our launcher + official Kodi, while disclosing that firmware trust is unresolved. If evidence of privileged malicious software remains and no clean firmware is possible, replace hardware.

## 8. Stage 5 — SimpleOS implementation, conditional after G4

### Build system and layout

- Pin an AOSP release with a sustainable patch strategy, host toolchain, manifests, kernel source and relevant device/vendor trees.
- Separate auditable open-source code from proprietary vendor inputs. Create software bill of materials (SPDX/CycloneDX), hashes and license notices; no third-party binary redistributions without permission.
- Establish development signing keys separate from offline production signing keys. No test keys in release; no secrets in Git/CI logs.
- Use minimal launchable set: Android framework/media/graphics/storage/network/Bluetooth/system settings, signed updater if needed, Kodi installer/known package, simple HOME launcher.
- Do not include unnecessary Google packages, OEM app stores, telemetry agents, ad frameworks, browser, voice assistant, root daemon, or general-purpose remote management.
- Protect partitions with AVB and dm-verity where supported, SELinux enforcing, restrictive service privileges, closed debug interfaces and appropriately configured firewall/network access. Preserve a readable, device-local update/recovery UI.
- Avoid permanent unsupported hacks in privileged services and never ship permissive SELinux policy as a 'temporary production fix'.

### Device bring-up order

1. On emulator/dev target: boot AOSP, signed release build test, launcher + Kodi workflow.
2. On **reversible target boot only**: framebuffer/display, D-pad/IR/BT, Ethernet, basic USB and Settings.
3. Wi-Fi driver/HAL, suspend/resume, persistent network configuration.
4. MediaCodec hardware acceleration, display modes, audio passthrough, file/network shares and Kodi playback.
5. Verified boot state, signed OTA, rollback, security patch maintenance and network monitoring.
6. Only after all gates and documented recovery: pilot persistent installation, with explicit owner approval for the first flash.

### Production security checklist

- Boot chain verifies expected image or documented residual limitations.
- SELinux enforcing; no unapproved privileged packages/daemons.
- Network analysis shows no unexpected background endpoints after clean boot and idle; allow documented OS time/update checks only if chosen.
- Kotlin launcher has no network permission or hidden services. Kodi and any add-on use separate appropriately bounded permissions.
- Latest feasible Android security patch support, dependency vulnerability review and update route are documented.
- Release hashes, signing, provenance, rollback image and recovery steps exist.
- The firmware can boot and restore after power loss, failed update and interrupted app upgrades, with no loss of device calibration.

## 9. Validation matrix and acceptance gates

| Gate | Pass condition | Current status |
|---|---|---|
| R0 — repository safe | Baseline inspected, unrelated PR preserved, plan isolated | **Passed for inspection** |
| G0 — exact device inventory | Build/kernel/partitions/boot state, Wi-Fi ID, recovery candidate | **Unverified** |
| G1 — launcher | Kotlin build, D-pad navigation, launches official Kodi, returns Home, Settings fallback | **Unverified** |
| G2 — stock audit | No unwanted ads with launcher, reversible package changes, measured network | **Unverified** |
| G3 — Wi-Fi | Reliable radio and network across reboot/resume, known driver/HAL root cause | **Unverified** |
| G4 — firmware feasibility | Authenticated third-party boot + reliable recovery without worsening security | **Unverified / hard stop for flashing** |
| G5 — AOSP functional | Display, remote, Ethernet, USB, Wi-Fi, Kodi playback/media modes | **Unverified** |
| G6 — security | AVB/SELinux, reviewed blobs, bounded network traffic, patch/update/rollback | **Unverified** |
| G7 — release | Recovery-tested, release-signed, rollback documented, owner hardware acceptance | **Unverified** |

**Minimum functional test cases**
- Power cycle ×5; unplug/replug HDMI; return from Kodi; keyboard and remote; Bluetooth pairing; Wi-Fi and Ethernet fallback; WPA2/WPA3 as supported; DHCP, DNS, reconnect, suspend/resume.
- Kodi: USB FAT32/exFAT/NTFS if OS supports, SMB/NFS if explicitly configured, H.264/H.265/AV1 sample clips, 1080p/4K, subtitles, multiple audio tracks, audio passthrough and frame rate/hardware acceleration. Report any platform-specific unsupported format.
- TV: CEC control, IR keys, focus, TV-safe margins, display changes, power loss/update failure.
- Security: permissions, app/process/service inventory, idle network capture with DNS and full gateway flow log, AVB state, verified release keys, enforced SELinux, unknown host investigation, vulnerability scan of build packages.
- Repeat narrower tests after each change, broaden before release. Tag any unrun test **Unverified**, never Passed.

## 10. Risks and explicit stop conditions

| Risk | Consequence | Control / stop condition |
|---|---|---|
| Locked Skyworth/Amlogic bootloader or OEM-signed chain | Cannot boot unsigned custom OS | **STOP** flashing until a tested legal owner-trust path is found |
| Irreversible partitions or calibration loss | Brick / no Wi-Fi / lost DRM keys | Backups and device-specific unbrick; stop if unavailable |
| Trusted execution environment and video blobs remain closed | Cannot prove complete OS trust | Inventory residual risk, don't claim total malware removal |
| Wi-Fi radio identity differs across revisions | Wrong driver/firmware causes malfunction | Collect real bus ID, kernel and firmware before coding |
| Missing Amlogic Android HAL/media support | Kodi loses 4K/HDR/acceleration | Demonstrate capability before swapping daily-use OS |
| Unlocking disables AVB / leaves OS rootable | May be less secure than vetted stock | Formal threat tradeoff; do not automatically proceed |
| Kodi third-party plug-ins | Supply-chain compromise | Official Kodi distribution; explicit add-on policy |
| Unmaintainable AOSP fork | Missing future security fixes | Patch ownership and cadence required for release |
| Broad package removal | Boot loop / remote loses input / no settings | Reversible one-package audit and restoration tests |
| License/DRM rights | Unsupported commercial streaming or redistribution | Keep licensed DRM outside MVP; obey binary redistribution terms |

**No-go criteria:** no tested recovery; incompatible boot chain; unavoidable unknown privileged installer in proposed build; SELinux requires permanent permissive mode; release AVB impossible without an unacceptable security downgrade; Wi-Fi radio fails without safe remedy; no realistic maintenance ownership.

## 11. Execution checklist for Codex / local hardware session

**Session A — no firmware writes**
1. Fetch latest main and inspect local worktree status, AGENTS.md if subsequently introduced, current docs/tests and open PR #1; preserve all unrelated edits.
2. Gather G0 read-only ADB logs and board details from device on an isolated test network; sanitise artifacts. Record verified fact vs inference.
3. Inspect vendor/measured network traffic. Compare November OTA and any newly released official patch. Do not automatically update the box.
4. Confirm whether user-trusted boot + recovery is realistic; document blocking evidence early.
5. Create smallest independent launcher skeleton with Kodi/Settings buttons and D-pad tests; keep existing media player unchanged.
6. Run focused tests and existing CI command, review the exact diff, report Passed/Failed/Blocked/Unverified.
7. Add actual results to docs/hardware/ (no serials/MACs/firmware dumps) and update relevant roadmap only when work happens. Open narrow PR(s) for code, no automatic merging/deployment.

**Session B — only if G4 feasibility and recovery proven**
1. Freeze baseline artifacts and reproducible restore; document explicit rollback.
2. Select AOSP baseline and vendor support approach; confirm licensing, boot signatures and build pipeline.
3. Bring up reversible nonpersistent boot; verify basic display, input, Ethernet, Wi-Fi.
4. Validate Kodi media stack against stock; implement hardening and update system.
5. Complete security/functional testing and review; first persistent flash requires a separately approved hardware procedure.

### User participation for hardware checks

Provide only the exact necessary command/physical action, its expected output, device/build version and known abort conditions. Never ask the user to blindly flash a community firmware. For routine visual testing, supply a concise page/state, action, expected result, viewport, remote key behavior and logs checklist.

## 12. Research sources / links (accessed or checked 10 Dec 2026)

Official and primary sources:
- Google Threat Intelligence Group, **Shutting the Door on the XCPE Botnet** (2 Nov 2026): https://cloud.google.com/blog/topics/threat-intelligence/shutting-the-door-on-the-xcpe-botnet
- Synthient, Videostrong XCPE research and **model-name caveat**: https://github.com/synthient/public-research/blob/main/2026/11/Videostrong/README.md
- MECOOL official firmware download page: https://www.mecool.com/pages/android-tv-box-download
- MECOOL KM2 Plus Deluxe Android 14 announcement (previous build C1.2.7_20250822): https://www.mecool.com/blogs/news/mecool-km2-plus-deluxe-android-14-update
- MECOOL KM2 Plus Deluxe specifications: https://www.mecool.com/products/mecool-km2-plus-deluxe
- Android Open Source Project, Verified Boot: https://source.android.com/docs/security/features/verifiedboot
- Official Kodi Android download and installation: https://kodi.tv/download/android/ ; https://kodi.wiki/view/HOW-TO:Install_Kodi_for_Android

Secondary leads, **not proof for this unit**:
- KM2 Plus Deluxe hardware teardown (Eardatec module; verify module ID): https://www.ixbt.com/live/tv/mecool-km2-plus-delux-tv-boks-na-amlogic-s905x-j-s-wifi6-podderzhkoy-dolby-atmos-dolby-vision10-i-hdr10.html
- CoreELEC forum boot experiments: https://discourse.coreelec.org/t/coreelec-on-mecool-km2-plus-deluxe/50659
- Community 2026 Wi-Fi failures: https://www.reddit.com/r/AndroidTV/comments/1y0llfb/mi_mecool_km2_plus_deluxe_ya_no_agarra_internet/

### Open questions to resolve from real hardware

- Exact PCB revision, active build, boot state, Wi-Fi bus identifier, failing component and signed recovery image?
- Is secure user-controlled boot possible on this exact model?
- Can current AOSP and Kodi use GPU/video decoding, HDMI CEC, audio and Wi-Fi without trusting OEM privileged software?
- Is the board worth sustaining with security updates, or is secure replacement hardware more economical?

## 13. Next decision

**Proceed now:** separate Kodi launcher, repository architecture and read-only firmware investigation.  
**Deferred:** custom firmware writes, bootloader changes, root or destructive debloat until device inventory, recovery and secure boot feasibility gates are passed.

The **platform goal is conditional**, not a guarantee that this particular locked device can safely run custom firmware. Prefer an evidence-backed secure outcome over a dramatic but irreversible flash.
