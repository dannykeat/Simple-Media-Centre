# Secure Android TV platform — KM2 Plus Deluxe

**Status:** Requirements clarified; implementation NOT started  
**Last research review:** 10 December 2026  
**Device:** MECOOL KM2 Plus **Deluxe** (not ordinary KM2 Plus)  
**Application:** General-purpose minimal Android TV installation; ordinary apps, app stores and USB/HDD access. Kodi is an optional media application, not the OS.  
**Platform name (working):** SimpleOS; minimal launcher in this repository  
**Safety principle:** no firmware writes until a recovery path and an authorised custom boot have both been demonstrated.

## Executive decision

Build an independent, open-source, ad-free **general-purpose Android TV installation**, with a normal app runtime, standard app installer, simple launcher/app drawer, app stores usable without mandatory sign-in, and access to attached USB/HDD drives. Kodi is one supported app, not the only app or a mandatory launcher destination. In parallel, perform read-only hardware, firmware, malware and Wi-Fi research. A minimalist AOSP-derived firmware is the desired outcome, **conditional** on verified bootloader access, driver support, recovery and security properties. A visually clean launcher is **not** evidence that vendor malware has been removed.

Do **not** spend time expanding the existing Kotlin media library, TMDB integration or Media3 player for this project. Kodi handles media-centre functionality when installed. The OS must also support other ordinary Android applications, file managers, browsers, utilities and TV apps. Keep the existing app and draft PR #1 untouched until a separate decision about archival or repurposing.

**Why two tracks?** A launcher offers a usable ad-free experience without risking the device. True control of background telemetry, privileged components, boot-time persistence and firmware security requires replacing or independently validating the operating system.

## 1. Scope, user experience and threat model

### Functional acceptance criteria

- Boot directly to a minimal, remote-friendly, advertisement-free Home screen with **All Apps**, **Store**, **Files/USB**, **Settings**, **Network** and configurable favourites. Kodi may be pinned when installed; it must not be the only accessible app.
- Standard Android application framework, package manager, installer, uninstall/update/permission settings, app switching and normal intents must remain operational. No mandatory accounts for OS use or local media.
- Default account-free store: **F-Droid**. Evaluate **Aurora Store anonymous mode** for many Play-distributed free applications and **Open Shelf** for TV-friendly open-source apps; stores are independently removable. No silent APK installation.
- **Google Play Store / Google Play Services only if legitimately licensed, compatible and authorised for the exact custom build**. Google sign-in is optional and cannot be required to boot/use the system. AOSP does not contain GMS. Do not copy Google packages from stock firmware into an unlicensed custom ROM.
- Manual APK installation from trusted publisher releases, with Android signature verification, origin display, normal installer confirmation, ability to uninstall and security-conscious updating. Where split-APK/bundle support is needed, use a vetted installer.
- Support broad Android app categories, not guaranteed every app: TV apps work with a D-pad; phone/touchscreen apps appear in All Apps but may need a USB/Bluetooth mouse or keyboard. Play Services, Play Integrity, licensed DRM, API/architecture and hardware requirements may make individual apps unavailable.
- Detect attached USB flash drives and HDDs at boot and on hotplug; allow file browsing, SAF/MediaStore access and Kodi access. FAT32 read/write, exFAT read/write, NTFS read required (write conditional on a safe verified implementation); no automatic formatting.
- External HDDs may need powered enclosures/hubs; test multi-partition drives, >4 GiB files, mount permissions, safe eject and reconnect without data loss. Preserve normal Android storage APIs and private application isolation.
- Wi-Fi and Ethernet, original remote/IR/Bluetooth where supported, audio/HDMI, video decoding and Android Settings must work. Kodi can manage local video, network shares and subtitles, without sign-in.
- Default Home app and separately installed stores/other apps can have different network permissions. Home must have no INTERNET permission, ads or analytics. No unsolicited privileged network activity is acceptable for a claimed clean release.
- Optional updates are signed, verifiable, recoverable and never silently forced. No firmware flash before tested exact-device recovery and secure custom boot. Licensed premium streaming/DRM compatibility is a disclosed conditional feature, not a promise.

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

## 4. Stage 1 — Minimal general-purpose Android launcher (safe first milestone)

Develop **launcher/** as an independent Kotlin Android HOME application without INTERNET permission; preserve existing media-player **app/** and PR #1. The launcher is a thin, accessible app switchboard — never a new store backend, Kodi skin or media player.

### Launcher behaviour
- Home: 4–8 large user-configurable favourites; default **All Apps**, **Store**, **Files/USB**, **Settings**, **Network**. Show **Kodi** only when installed or pinned. Preserve user-selected favourites across restarts.
- All Apps: discover and launch both Android TV/Leanback and normal smartphone LAUNCHER activities, showing the app icon and label. Respect current Android package visibility rules; handle unavailable or unlaunchable packages gracefully. Do not assume every app is navigable with a remote.
- D-pad directional focus, OK, Back/Home, focus restoration, accessibility labels, keyboard and mouse operation. Include a safe path to Android system Settings, installer and network even if the launcher crashes.
- No online recommendations, ad IDs, tracking SDKs, background update agents or network permissions. No root or silent install power. Prefer supported Android platform APIs.
- App install/update/uninstall uses the normal permission controller, Android package installer and user confirmation. Do not globally enable unknown sources. Expose ordinary App Info/settings.
- Kodi is installed from a verified official release if desired and can be launched like any other app. No auto-launch into Kodi by default. Official download: https://kodi.tv/download/android/

### App stores and Google compatibility

| Mechanism | Login | Purpose | Important limitation |
|---|---|---|---|
| [F-Droid](https://f-droid.org/) | No | Primary open-source app repository and updater | Limited catalogue; verify package signing, project updates and remote usability. |
| [Aurora Store](https://auroraoss.com/aurora-store) | Anonymous mode typically works without a personal Google login | Downloads many Google Play-distributed free apps | Talks to Google servers; anonymous account availability, device identification, regional restrictions, paid apps and Play Services dependencies can limit functionality. Treat as an optional, independently permissioned app. |
| [Open Shelf](https://github.com/wingedpanther/openshelf) | No account for supported public GitHub releases | Optional curated remote-friendly open-source Android TV app catalogue | Not a universal app store; verify trust and maintenance before bundling. |
| Google Play Store / GMS | Google sign-in normally required for Play | Optional legitimately certified ecosystem | Not included in AOSP. Licensing/certification for our custom image is **unverified and blocked by default**; do not redistribute extracted proprietary APKs. |
| Direct publisher APK / APK bundle | No | Install apps outside stores | Confirm package signature, source, split-package requirements, updates and user approval; never fetch from untrusted aggregators. |

Keep Android PackageManager, PackageInstaller, PermissionController, user app management, downloads provider, TLS/certificate store, Android WebView where needed, native shared libraries/ABI support, and proper package signature enforcement. Removing these to save space undermines the general-app requirement. **microG** may be assessed separately for certain app APIs, but is neither certified GMS nor a guaranteed Play Integrity/DRM substitute; do not enable signature-spoofing or weakened security by default.

### USB, external drives and normal file access

- Preserve Android USB host support, kernel mass-storage/UAS support where supported, **vold**, StorageManagerService, MediaStore, **DocumentsUI**, Storage Access Framework and system file-picker UI. Apps receive only their authorised storage access.
- Mount USB flash drives and HDDs in a standard discoverable way. Provide a simple trusted file manager for browse/copy/move/rename/delete where writable, plus disk space, file properties and **safely eject** action.
- Test FAT32 **read/write**, exFAT **read/write**, NTFS **read** and separately NTFS **write** if a secure, maintainable driver exists. FAT32 cannot store individual files over 4 GiB. ext4 and encrypted external media are stretch goals, not promised.
- Test multiple attached drives/partitions, mount after cold boot, hotplug, sleep/wake, hub/drive power issues, large 4K files, directory permissions, Unicode paths, and safe reconnection after power loss. Never format or overwrite an external drive without explicit separate approval and backup.
- Test **Kodi and a normal file manager** independently reading each mounted supported filesystem; compare USB access through SAF/MediaStore with app-specific permissions on target Android. Test read/write with removable sample data, never the owner's live media first.
- SMB/NFS are optional app-provided features and do not replace physical USB/HDD support.

### Stage 1 validation / acceptance

**G1:** app builds/test/lint; D-pad focus and All Apps; HOME/Back and recovery; optional Kodi opens/returns; settings; F-Droid installs a signed sample app without login; Aurora anonymous mode is attempted and any limitation documented; APK install/update/uninstall by user confirmation; ordinary non-TV APK appears and can be operated via optional pointer where necessary; no HOME INTERNET permission or unexpected traffic. Test emulator then real box. **Do not disable the OEM launcher until fallback is validated.**

**G1-storage:** USB mounts/hotplug, file manager, FAT32/exFAT/NTFS matrix, >4 GiB file, file permission prompts and eject are demonstrated on the actual hardware. This gate is distinct from UI testing and can be blocked by faulty stock firmware.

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

**Preferred if G4 passes: Minimal AOSP-based general-purpose Android.** Build the normal app runtime, graphics/media, compatible Android package installer, PermissionController, file picker/DocumentsUI, vold and storage/filesystem drivers, network, Bluetooth, trusted stores and settings. Remove OEM apps/telemetry/services without sacrificing normal app compatibility. AOSP has no licensed Google Play Store; F-Droid and assessed Aurora Store are the account-free route.

**Research alternative: GSI** if bootloader/partition/vendor compatibility permits it. A GSI does not replace broken Wi-Fi kernel/vendor drivers or guarantee USB, media codecs or Play services. This is a feasibility experiment, not proof of a usable/secure daily OS.

**CoreELEC/Kodi-focused Linux is not a suitable target** because it cannot satisfy the user's requirement for common Android apps and stores. Its device bring-up work may still be useful as hardware reference; do not flash a community image based solely on a similar model name.

**Fallback:** isolated stock Android + our launcher + vetted F-Droid/Aurora installation and normal USB file handling, while explicitly noting the unresolved privileged-firmware trust. If the OEM firmware is compromised and cannot be made trustworthy, replacement hardware may be safer than a cosmetically clean installation.

## 8. Stage 5 — SimpleOS implementation, conditional after G4

### Build system and layout

- Pin an AOSP release with a sustainable patch strategy, host toolchain, manifests, kernel source and relevant device/vendor trees.
- Separate auditable open-source code from proprietary vendor inputs. Create software bill of materials (SPDX/CycloneDX), hashes and license notices; no third-party binary redistributions without permission.
- Establish development signing keys separate from offline production signing keys. No test keys in release; no secrets in Git/CI logs.
- Use the minimum **complete** compatible Android app runtime: PackageManager/PackageInstaller, PermissionController, DocumentsUI/SAF, MediaStore, USB/vold/filesystem support, network, Bluetooth, graphics/media, system settings, signed updater, ad-free HOME launcher and optional account-free stores. Kodi remains an ordinary optional app.
- Do not include unnecessary Google packages, OEM app stores, telemetry agents, ad frameworks, browser, voice assistant, root daemon, or general-purpose remote management.
- Protect partitions with AVB and dm-verity where supported, SELinux enforcing, restrictive service privileges, closed debug interfaces and appropriately configured firewall/network access. Preserve a readable, device-local update/recovery UI.
- Avoid permanent unsupported hacks in privileged services and never ship permissive SELinux policy as a 'temporary production fix'.

### Device bring-up order

1. On emulator/dev target: boot AOSP, signed release build test, installer, app drawer, no-login store and optional Kodi workflows.
2. On **reversible target boot only**: framebuffer/display, D-pad/IR/BT, Ethernet, USB mounts and file picker, apps, installer and Settings.
3. Wi-Fi driver/HAL, suspend/resume, persistent network configuration.
4. General Android app compatibility, store package updates, FAT32/exFAT/NTFS USB access, MediaCodec acceleration, display modes, audio passthrough, Kodi media playback and file/network shares.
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
| G1 — launcher/apps | Home and All Apps work; normal Android installer/settings; optional Kodi; vetted no-login app store | **Unverified** |
| G2 — stock audit | No unwanted ads with launcher, reversible package changes, measured network | **Unverified** |
| G3 — Wi-Fi | Reliable radio and network across reboot/resume, known driver/HAL root cause | **Unverified** |
| G4 — firmware feasibility | Authenticated third-party boot + reliable recovery without worsening security | **Unverified / hard stop for flashing** |
| G5 — AOSP functional | Display, remote, Ethernet, Wi-Fi, app installs/stores, USB/HDD mounting/filesystems, Kodi/media modes | **Unverified** |
| G6 — security | AVB/SELinux, reviewed blobs, bounded network traffic, patch/update/rollback | **Unverified** |
| G7 — release | Recovery-tested, release-signed, rollback documented, owner hardware acceptance | **Unverified** |

**Minimum functional test cases**
- Power cycle ×5; unplug/replug HDMI; return from Kodi; keyboard and remote; Bluetooth pairing; Wi-Fi and Ethernet fallback; WPA2/WPA3 as supported; DHCP, DNS, reconnect, suspend/resume.
- App compatibility: F-Droid install and update without login; Aurora anonymous availability and transparent Google network traffic; user-approved APK install/uninstall; app drawer launches TV and conventional phone apps; mouse/keyboard fallback; no guarantee for GMS/Play Integrity/DRM-dependent apps.
- USB/HDD: FAT32/exFAT read/write, NTFS read and conditional write, multi-partition, large files, power-limited HDD/hub, hotplug, safe eject, Unicode names, cold boot/sleep, Android SAF/file-picker app permissions; do not write to the owner's original media during early tests.
- Kodi (optional): mounted USB, SMB/NFS if explicitly configured, H.264/H.265/AV1 sample clips, 1080p/4K, subtitles, multiple audio tracks, audio passthrough and frame rate/hardware acceleration. Report unsupported features.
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
| Play/GMS/DRM rights | No entitlement to bundle Google Play or guarantee certified apps | Default to account-free alternatives; license checks before any proprietary GMS inclusion |
| USB/HDD filesystem and power | Drives won't mount, data corruption or damage | Read-only trial, powered HDD where necessary, filesystem matrix, safe-eject tests; no formatting |

**No-go criteria:** no tested recovery; incompatible boot chain; unavoidable unknown privileged installer in proposed build; SELinux requires permanent permissive mode; release AVB impossible without an unacceptable security downgrade; Wi-Fi radio fails without safe remedy; no realistic maintenance ownership.

## 11. Execution checklist for Codex / local hardware session

**Session A — no firmware writes**
1. Fetch latest main and inspect local worktree status, AGENTS.md if subsequently introduced, current docs/tests and open PR #1; preserve all unrelated edits.
2. Gather G0 read-only ADB logs and board details from device on an isolated test network; sanitise artifacts. Record verified fact vs inference.
3. Inspect vendor/measured network traffic. Compare November OTA and any newly released official patch. Do not automatically update the box.
4. Confirm whether user-trusted boot + recovery is realistic; document blocking evidence early.
5. Create smallest independent launcher with All Apps/Store/Files/Settings plus optional Kodi; test normal installer, no-login store and D-pad; keep existing media player unchanged.
6. Run focused tests and existing CI command, review the exact diff, report Passed/Failed/Blocked/Unverified.
7. Add actual results to docs/hardware/ (no serials/MACs/firmware dumps) and update relevant roadmap only when work happens. Open narrow PR(s) for code, no automatic merging/deployment.

**Session B — only if G4 feasibility and recovery proven**
1. Freeze baseline artifacts and reproducible restore; document explicit rollback.
2. Select AOSP baseline and vendor support approach; confirm licensing, boot signatures and build pipeline.
3. Bring up reversible nonpersistent boot; verify basic display, input, Ethernet, Wi-Fi.
4. Validate general app installation, alternative stores, USB/HDD storage and optional Kodi media stack against stock; implement hardening and update system.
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
- AOSP overview and Google Mobile Services eligibility/licensing: https://source.android.com/docs/setup/about
- AOSP external USB storage: https://source.android.com/docs/core/storage ; https://source.android.com/docs/core/storage/config
- Android file manager/storage permissions: https://developer.android.com/training/data-storage/manage-all-files
- Android TV input/hardware compatibility: https://developer.android.com/training/tv/get-started/hardware
- F-Droid: https://f-droid.org/
- Aurora Store and anonymous mode: https://gitlab.com/AuroraOSS/AuroraStore ; https://auroraoss.gitbook.io/wiki/troubleshooting-and-faqs/faqs/aurora-store
- Open Shelf TV app-store candidate: https://github.com/wingedpanther/openshelf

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

**Proceed now:** general-purpose Android launcher/app drawer, no-login store and USB/HDD validation, repository architecture and read-only firmware investigation.  
**Deferred:** custom firmware writes, bootloader changes, root or destructive debloat until device inventory, recovery and secure boot feasibility gates are passed.

The **platform goal is conditional**, not a guarantee that this particular locked device can safely run custom firmware. Prefer an evidence-backed secure outcome over a dramatic but irreversible flash.
