# Secure Android TV platform — KM2 Plus Deluxe

**Status:** Research plan refreshed; legacy media player removed on this PR branch; launcher and custom firmware NOT yet implemented  
**Last research review:** 11 December 2026 (virtual development workflow added; XCPE/OTA/Wi-Fi research reviewed 10 Dec)  
**Device:** MECOOL KM2 Plus **Deluxe** (not ordinary KM2 Plus)  
**Application:** General-purpose minimal Android TV installation; ordinary apps, app stores and USB/HDD access. Kodi is an optional media application, not the OS.  
**Platform name (working):** SimpleOS; minimal launcher in this repository  
**Safety principle:** no firmware writes until a recovery path and an authorised custom boot have both been demonstrated. Analyse OTA artifacts offline first; a signed Google-hosted OTA is not by itself evidence that the image is malware-free.

## Executive decision

Build an independent, open-source, ad-free **general-purpose Android TV installation**, with a normal app runtime, standard app installer, simple launcher/app drawer, app stores usable without mandatory sign-in, and access to attached USB/HDD drives. Kodi is one supported app, not the only app or a mandatory launcher destination. In parallel, perform read-only hardware, firmware, malware and Wi-Fi research. A minimalist AOSP-derived firmware is the desired outcome, **conditional** on verified bootloader access, driver support, recovery and security properties. A visually clean launcher is **not** evidence that vendor malware has been removed.

Do **not** spend time expanding the existing Kotlin media library, TMDB integration or Media3 player for this project. Kodi handles media-centre functionality when installed. The OS must also support other ordinary Android applications, file managers, browsers, utilities and TV apps. On this new-platform branch, retire the old media-player app and its obsolete CI/build setup. Historical versions remain recoverable through Git history and unrelated draft PR #1, which is not rewritten, merged or deleted.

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

### Security evidence, December 2026 incident timeline and confidence

The project is driven by a **documented firmware-level compromise**, but the exact status of this specific KM2 Plus **Deluxe** has **not** been tested. Separate findings about the OEM family, a related KM2 Plus unit and this particular device.

| Date/event | What the evidence actually establishes | Confidence and limitation |
|---|---|---|
| **2 Nov 2026:** Google's XCPE report | Google Threat Intelligence attributes deliberate development/operation of the XCPE system-level backdoor to **Videostrong**, with over 1.3 million set-top boxes enrolled. Google disrupted C2 infrastructure and banned Videostrong from future preloaded-Google-app partnerships. | **High** for campaign/attribution; **does not prove** this unit's current state. |
| **Nov 2026:** Synthient's model list | The literal model string **`KM2PLUSDELUXE`** appears among observed campaign devices. Synthient explicitly says a matching model name alone is insufficient to prove infection. | **High** for model exposure; **unverified** for this unit. |
| **6–21 Nov 2026:** Community investigations | An independent researcher observed an **ordinary KM2 Plus** update to `C1.3.3` that still contained XCPE, then `C1.3.5_20261111` (installed **21 Nov**) that wiped the unit and removed the inspected XCPE APKs from `/oem` and `/system`. | **Credible device-specific reverse engineering**, but **not** a validated Deluxe firmware diff. Preserve variant distinction. |
| **20 Nov 2026:** MECOOL firmware announcement / user reports | Firmware rollout involved factory resets; multiple **KM2 Plus Deluxe** owners reported Wi-Fi becoming unusable shortly afterwards, and MECOOL acknowledged investigation of the fault. | **Strong evidence of update-triggered regression**; precise cause unknown. |
| **28 Nov 2026:** OTA catalogue | A Google-hosted **A/B full OTA**, `C1.3.5_20261111`, `YYC` / `HP4414-MECOOL`, Android 14, patch level **2026-04-05**, with **`wipe=true`**, is catalogued. The OTA catalogue calls it **KM2 PLUS**, and metadata also references Skyworth `HP4424`. | **Useful reproducible comparison artifact**, but its board/target identity must be checked before claiming it matches **Deluxe**. **Never flash** on name similarity. |
| **6 Dec 2026:** Distributor statement | Nology told MyBroadband that Google/MECOOL pushed forced firmware replacements specifically to remove XCPE. Nology reported testing clean firmware and certification for models it covered, explicitly naming **KM7 Plus / KD3** as available at that point. | **Supports security-remediation purpose**, **does not independently certify the Deluxe as clean**. Google's primary attribution to Videostrong conflicts with Nology's downstream-abuse explanation; prefer Google's evidence. |
| **Late Nov–10 Dec 2026:** Wi-Fi repair status | Owners report a pending correction and Google certification; as of this research review **no newer Deluxe repair build has been verified here**. | User/customer reports are secondary; periodically recheck the official OTA before work. |

**Do not confuse four distinct claims:** (1) a model appeared in botnet telemetry; (2) a particular firmware image contains or lacks specific XCPE artifacts; (3) a particular *device* is currently clean; (4) its **entire secure boot chain** is independently trustworthy. Each needs different evidence. A reset, no suspicious DNS or a benign malware-scan result does not establish (3) or (4).

**How XCPE persisted:** Google's report identifies a privileged `x.cpe` / `com.oemservice` backdoor, sometimes paired with `com.abc.nexus`, installed from an OEM partition into `/data`. Modules enabled advertising fraud, residential-proxy routing and remote commands. On related KM2 Plus retail images, an independent researcher identified `/system/priv-app/app_xcpe_preset` and `/oem/app_xcpe_ext_sign` as persistence components. These are **investigative leads**, not an exhaustive detection rule. Inventory the partition-level installer, OTA/update services, privileged permission grants, `init` scripts and any other reinstalls, not only the installed package list.

**Remaining signing trust concern:** the independent KM2 Plus analysis found `C1.3.5` system APKs still signed with the platform certificate previously used for XCPE. This shows continuity of a privileged signing **trust boundary**, not proof that the private key was stolen or that new malware remains. Determine whether firmware/OTA boot signatures and platform-APK signing use distinct keys. We must not reuse OEM private keys or claim that retaining this signature automatically makes the remediation malicious.

**Wi-Fi causality:** the emergency firmware is a plausible common cause because of tight timing and reports on Deluxe units; there is **no substantiated evidence of malware intentionally disabling the radio**. Earlier reports claimed Linux kernel versions **5.15.153 → 5.15.196** after updating; treat these as **unverified third-party observations** until measured on a matching target/image. Candidate failures: wrong `vendor_dlkm` module or ABI, device-tree/regulator/PCIe init, radio calibration/firmware loading, Android Wi-Fi HAL/interface mismatch, SELinux rules, or framework network configuration. Validate each hypothesis rather than assuming a broken driver.

### Second-pass research and prioritisation (10 Dec 2026)

**New specific lead:** MECOOL's official support page has a separate **KM2 PLUS DELUXE** firmware download link. This is a useful exact-model source but the linked file's version, build fingerprint, cryptographic provenance and security status were **not independently inspected** here. Record checksum and metadata offline before relying on it; the ordinary KM2 Plus `YYC/HP4414` OTAChecker entry is **not a Deluxe flash candidate**. Official index: https://www.mecool.com/pages/android-tv-box-download .

**Current repair status:** A recheck of official notices and dated reports through **10 Dec 2026** did **not** identify a confirmed new **Deluxe-specific** Wi-Fi repair build. MECOOL's November statement acknowledged that some Deluxe units lose Wi-Fi after the update; Dec 7 community comments still described a pending fix. A support statement is neither a shipped OTA nor evidence of a tested repair. Never use a cached forum build as a trusted recovery image. See https://chinagadgetsreviews.com/mecool-firmware-update-announcement.html and https://www.reddit.com/r/AndroidTV/comments/1y189j4/mecool_firmware_update_announcement/ .

**App certification is a separate failure mode:** dated user reports also allege Play Protect uncertified warnings following the same update. This must be tested on the user's exact device alongside Wi-Fi and Ethernet. It would affect the feasibility of common commercial apps **even if network connectivity is repaired**. Forum evidence only: https://support.google.com/android/thread/478486507/mecool-km2-plus-deluxe-cihaz%C4%B1n-sertifikas%C4%B1n%C4%B1-kaybetmesi-hakk%C4%B1nda .

**Critical path reordered:** (1) evidence preservation, exact-device fingerprint and recovery; (2) isolated launcher/store/USB experiment independent of firmware; (3) official Wi-Fi fix audit; (4) ROM feasibility decision; (5) only then AOSP engineering. This reduces the risk of spending months on unflashable proprietary hardware. A custom launcher eliminates home-screen ads but **does not neutralise privileged OEM malware**.

### Immediate household-network security policy

- Treat the box as **potentially exposed**; keep it off the trusted home LAN. For read-only investigations, use isolated Ethernet with outbound firewall restrictions, no east-west access to household devices, logging and preferably a sacrificial/test router. Do not sign into personal Google accounts or store unrelated credentials.
- The reported takedown of C2 domains does not neutralise any remaining privileged backdoor or prevent new infrastructure. Packet capture is a **runtime signal only**, not evidence of an uninfected image.
- Do not downgrade to any XCPE-era image for convenience, run an untrusted 'XCPE cleaner', disable OTA blindly, or sideload APKs from random mirrors. Temporary stock mitigations cannot satisfy the SimpleOS security acceptance criteria.
- For any suspected compromised box that previously accessed the main LAN, review router/DNS logs and LAN exposure; rotate credentials **only if there is evidence or credible possibility of exposure**, using a separate trusted device. Avoid indiscriminate assumptions about stolen accounts.
- Keep private serial numbers, MAC addresses, Google identifiers, certificates/keys, Wi-Fi credentials and full customer logs **off public GitHub**. Store only redacted logs, hashes and evidence provenance.

**Incident source quality:** Google's primary attribution and protocol analysis: https://cloud.google.com/blog/topics/threat-intelligence/shutting-the-door-on-the-xcpe-botnet ; model strings/IOCs: https://github.com/synthient/public-research/blob/main/2026/11/Videostrong/README.md ; hands-on **KM2 Plus, not Deluxe** teardown: https://github.com/javier3822007/xcpe-mecool-km2plus ; distributor statement (6 Dec): https://mybroadband.co.za/news/security/681545-google-and-supplier-fixing-compromised-android-tv-boxes-that-are-popular-in-south-africa.html .

## 2. Repository baseline and development boundaries (10 Dec 2026)

Repository: https://github.com/dannykeat/Simple-Media-Centre

- **main at inspection:** `ad9ba25d0e902328cb2c63b8363df34589a94574`, still containing the abandoned media player. It is **not modified** by this draft PR.
- **Active migration branch:** `plan/secure-android-tv-km2-deluxe`, draft **PR #2**. This branch retires the previous `app/` Kotlin player (video scanning, TMDB, Media3), its old parser test, Android-only root Gradle files, obsolete CI and old product roadmap. These features have **no dependency** needed by the planned launcher or Kodi.
- **Unrelated legacy branch/PR #1:** `feature/library-usability-playback`; deliberately preserved for historical access, not to merge into SimpleOS. Git history retains the removed source; no destructive history rewrite.
- **New branch is documentation-first:** firmware source, launcher APK, hardware evidence and builds are **not yet present**. In particular, do not represent a removed media-player CI job as a passing Android test.
- **No `AGENTS.md` or device-specific AOSP source** was found at inspection. Future sessions must recheck branch instructions and active work first.

**When implementation begins, use this minimal layout:**

- `launcher/` — independent Kotlin HOME/Leanback app without INTERNET permission; **new application ID**, not an in-place upgrade of the old media-library app. Do not migrate or silently overwrite old media-app preferences.
- `docs/plans/secure-android-tv-km2-plus-deluxe.md` — one canonical platform plan.
- `docs/hardware/` — redacted, observed target inventory and recovery evidence, only when captured.
- `device/` or `firmware/` — AOSP device sources **only after verified boot/recovery feasibility**, with vendor blobs handled outside Git.
- `scripts/` — minimal read-only diagnostic helpers if needed.

Set up new tests and CI **with the first actual launcher source**, not before it exists. Avoid speculative dependencies, Kodi forks, duplicate media scanners, TMDB implementations and generic privileged services.

## 2A. Virtual development environment — fast feedback without flashing (planned)

**Decision:** create a **functional Android TV virtual device, not an exact KM2 Plus Deluxe hardware emulator**. Use virtualization to develop/test the new launcher, Android package handling, stores, permissions, Kodi and most file-manager workflows. Use **offline firmware analysis + the real box** for Amlogic/Realtek boot chain, radio, USB, hardware media and recovery. Do not turn full SoC emulation into an early project requirement: modelling proprietary Amlogic secure world, PCIe/Wi-Fi, video, boot ROM and OEM boards would be another large reverse-engineering project and still wouldn't validate real-world device safety.

### V0 — quickest route: Android Studio Android TV virtual device (Windows)

- On a developer PC with **AMD-V/SVM** enabled, install Android Studio, SDK Platform Tools and Android Emulator; use **Windows Hypervisor Platform (WHPX)** for hardware-accelerated **x86_64** TV AVD on Windows 11. Confirm hypervisor available with `emulator -accel-check` before assuming acceleration works. Avoid ARM64 guest image on an AMD/x86 host for routine iteration due to unavailable matching VM acceleration.
- Create an **Android TV** virtual device with an Android version near the target firmware (**Android 14/API 34 for baseline if available**) plus a second newer API image only if specific compatibility tests require it. Use 1080p TV layout, a representative DPI, D-pad keys and no touch assumption. Prefer a **Google APIs/TV image only to test compatibility**, not as proof of a Google-free AOSP system.
- Start with a **pristine snapshot**; install independent `launcher/` app via ADB, explicitly select it as the Home handler, then test All Apps, ordinary LAUNCHER and LEANBACK_LAUNCHER apps, Settings, Back/Home, focus, keyboard/mouse fallback, app crashes and recovery. Do not delete the original Home handler from the emulator.
- Install official Kodi and sample publisher-signed apps through user-confirmed workflows. Test F-Droid without sign-in, and Aurora anonymous mode **only when compatible with the chosen image**; record failures due to image architecture, Google dependencies or bot detection instead of declaring the platform incompatible.
- Populate the emulator's **simulated SD/shared storage** with synthetic filenames and test file picker, DocumentsUI, SAF grants, MediaStore access, unicode, >4 GiB images when suitable, and Kodi's ordinary Android file APIs. **Not a real USB test:** Google notes Android Emulator has **no virtual USB controller**; hotplugging a host HDD, actual vold/USB mass storage, NTFS/exFAT drivers, power and physical mount behaviour remain hardware-only.
- Maintain clean/reproducible snapshots: pre-install, launcher working, app/store test, and known regression. Avoid embedding personal accounts, credentials or untrusted APKs in shared snapshots. Automate narrowly (build → install → a few ADB/UI smoke tests) while routine visual checks stay with the user.

**V0 acceptance gate:** emulator boots consistently; new launcher/Home and D-pad operate; Settings and original Home remain recoverable; representative app install/uninstall and simulated storage access pass; APK unit/lint checks pass. All actual box hardware/security gates **remain Unverified** even if V0 passes.

### V1 — AOSP OS-level virtual test: Cuttlefish (deferred until firmware design)

- When real firmware feasibility has been investigated, develop the **platform image** separately with **Google Cuttlefish** on a Linux host with usable **KVM**. Test PackageManager, PermissionController, DocumentsUI, SELinux policy, init services, proprietary-package exclusion, verified configurations, updater UX and non-privileged app runtime. Cuttlefish on Windows/WSL2 is *not* the default starting point; nested KVM can complicate setup. Prefer a dedicated Linux environment if this stage becomes justified.
- A full AOSP build is a substantial engineering step, not equivalent to starting a TV emulator. Google's current host planning recommendation is at least **400 GB free disk space** for source and build; check actual storage before fetching. Keep Git/AOSP checkouts, downloaded firmware samples and build outputs out of this small application Git repository.
- Cuttlefish emulates **generic Android virtual HALs**, not the KM2 Plus Deluxe's Amlogic S905X4-J SoC, Skyworth/MECOOL boot chain, Realtek WLAN PCIe module or vendor media decoders. A green Cuttlefish build does **not** validate AVB key enrollment, device firmware compatibility, true Wi-Fi, USB/HDD drivers, HDCP/HDR or hardware recovery.

**V1 acceptance gate:** independently built AOSP image boots in Cuttlefish, no-login base OS functions as designed, expected packages/SELinux and network policies pass, and required features are demonstrated with virtual HALs. All target-board tests remain separately blocked until real-device testing.

### V2 — device-in-loop validation: the real MECOOL unit (always required)

- Before first write: read-only inventory and exact-firmware OTA comparison, an **independently demonstrated recovery path**, and G4 secure custom-boot feasibility. Keep the box network-isolated.
- Test real USB flash drive/HDD FAT32/exFAT/NTFS, physical ports/power, Bluetooth and IR remote, Wi-Fi/RTL8852BE driver and firmware, Ethernet, HDMI CEC, hardware codecs/HDR, suspend/resume, signed boot/rollback.
- Feed sanitized ADB/logcat/kernel logs back into reproducible virtual or unit-level test cases where possible (for example: no Wi-Fi HAL service, missing DocumentsUI or storage permission denied). **Mocks reproduce Android framework failure handling, not the electrical or kernel failure itself.**
- Do not execute XCPE samples in a normal Android TV emulator. **Static analysis** of properly sourced firmware and sanctioned malware research remain in an isolated offline environment; never conflate malware execution or a quiet VM trace with proof the real firmware is clean.

**Final rule:** ship nothing to the real box based only on emulator/Cuttlefish success. V0 and V1 accelerate UI/platform work; G0/G3/G4/G5/G6/G7 still require target evidence.

Official developer references:
- Android TV AVD: https://developer.android.com/training/tv/get-started/create
- Android Emulator/AVD: https://developer.android.com/studio/run/emulator ; https://developer.android.com/studio/run/managing-avds
- Windows AMD/WHPX acceleration: https://developer.android.com/studio/run/emulator-acceleration
- USB limitations: https://developer.android.com/studio/run/advanced-emulator-usage
- AVD snapshots: https://developer.android.com/studio/run/emulator-snapshots
- Cuttlefish with Linux/KVM: https://source.android.com/docs/devices/cuttlefish/get-started
- AOSP build host requirements: https://source.android.com/docs/setup/start/requirements

## 3. Hardware and firmware evidence gathering — Stage 0 (mandatory)

Reported hardware from a published teardown of a KM2 Plus Deluxe sample:
- Amlogic S905X4-J, Mali G31; Wi-Fi 6.
- Skyworth HP44x / YYC device family (board revision must be independently checked).
- Eardatec 8852BER3BB wireless module, reported Realtek RTL8852BE family; do **not** assume every revision uses identical IDs, radio firmware or kernel module.
- Realtek RTL8211P Ethernet in reviewed sample.
- Published retail specifications: 4 GB RAM / 32 GB storage, HDMI/USB, Wi-Fi 6; verify specific unit.
- A verified OTA metadata **lead** is the 886.64 MB full A/B `C1.3.5_20261111` Android 14 payload in OTAChecker (Google-hosted download), target `YYC` / `HP4414-MECOOL`, `wipe=true`. **OTAChecker labels this KM2 PLUS; do not assume it is the correct image for DELUXE**. Compare on-device fingerprint and board/boot/product names before using it even for a model-specific conclusion.
- The reported 2026 November OTA build **C1.3.5_20261111** has been associated with factory reset and Deluxe Wi-Fi failures. The actual build running on this user's box is **not captured here**. Compare OTA signature, payload metadata and partition names with the actual target.

### Required physical inspection

1. Record exact model label, serial only in private notes (not public Git), PCB/board revision if safely inspectable, original OS/OTA date and hardware configuration. Avoid opening the device unless needed and with power removed.
2. Record Android build fingerprint, security patch date, kernel version/config, bootloader state, verified-boot status, partition map, mounted partitions, PCIe/USB IDs and installed package inventory. Confirm diagnostic commands available on the retail firmware.
3. Identify whether Wi-Fi cannot toggle on, toggles but discovers no SSIDs, fails to authenticate, or disconnects. Test 2.4/5 GHz only on an isolated test network; collect logs and compare reboot.
4. Identify WLAN kernel driver/firmware filenames, **real PCI or bus ID**, Android Wi-Fi HAL variant, `vendor_dlkm` and `odm_dlkm` module inventory, kernel module version/ABI, SELinux denials, MAC/calibration data availability, rfkill/power management and regulatory domain. Compare kernel version to any earlier recorded value; do not assume a community-reported version applies.
5. Determine recovery buttons, recovery/download mode, USB burn tool / Amlogic flashing mode, UART pads (if needed), eMMC boot partitions, A/B or non-A/B layout, dynamic partitions, AVB key enrollment availability and whether any documented external boot is possible. **A/B OTA metadata for a related image is not proof of the Deluxe partition layout or a safe rollback slot**.
6. Capture a **device-specific, checksummed restore path** and a **known-good original firmware image** from a trustworthy source before a single write. Back up device-specific calibration, MAC addresses and unique partitions by supported read-only procedures. Never share these in a public repository.
7. Investigate the MECOOL official corrective OTA and compare it with current firmware before attempting custom WLAN fixes. Record **the date actually observed**, target build fingerprint, hardware identity, signature and SHA-256, not only the announcement date. Verify a model-specific fix by testing Wi-Fi; a published OTA or certificate does not guarantee functionality.

### Read-only firmware acquisition and evidence handling

1. Locate exact-device OTA links through **MECOOL's official downloads** and Google update metadata. The [C1.3.5 OTA catalogue entry](https://otachecker.com/ota/3011) is a **research lead, not an authorised Deluxe flash file**. Do not store large OTA archives in public Git; store the source URL, access date, SHA-256 and build metadata only.
2. Offline inspect `META-INF/com/android/metadata`, `payload_properties.txt`, update package signature, `payload.bin` and its partition manifest using reputable, pinned, reproducible tools. The catalogue reports `type=AB`, `wipe=true`, patch `2026-04-05` and nine named partitions including `vendor_dlkm`, `odm_dlkm`, `boot`, `vendor` and `system`; confirm these from the downloaded bytes rather than relying on a catalogue transcript.
3. Extract the available **old and remediated** images *offline* into a sandbox: compare `system`, `product`, `system_ext`, `vendor`, `odm`, `oem` where present, `boot`, `dtbo`, and driver modules. A missing `oem` in one payload manifest does **not** alone prove that the device partition was erased; verify actual post-update mounts/content.
4. Record for every artifact: exact hardware/build applicability; download origin; filename; SHA-256; signer/cert fingerprint; format; OTA preconditions; build timestamp vs actual delivery date; partition map and presence/absence of each indicator. Treat files as untrusted input to sandboxed parsers.
5. Preserve a known-good **recovery** image separately from an older **infected study sample**; never confuse the two. Do not boot the sample, run malware, redistribute proprietary dumps or send suspected malware to generic cloud scanners without reviewing privacy/legal implications.

**Analysis deliverables:** machine-readable `firmware-manifest` (hashes/versions/targets only), redacted `wifi-diff` table (file/module/driver/config changes), redacted `xcpe-diff` table (path/package/signature/privileges/persistence), and an explicit **unknowns** section. No clean/safe labels without independent evidence.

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

Develop **launcher/** as an independent Kotlin Android HOME application without INTERNET permission; the obsolete media-player source is removed from this branch, while unrelated PR #1 and Git history are preserved. The launcher is a thin, accessible app switchboard — never a new store backend, Kodi skin or media player.

### Launcher behaviour
- Home: 4–8 large user-configurable favourites; default **All Apps**, **Store**, **Files/USB**, **Settings**, **Network**. Show **Kodi** only when installed or pinned. Preserve user-selected favourites across restarts.
- All Apps: discover and launch both Android TV/Leanback and normal smartphone LAUNCHER activities, showing the app icon and label. Respect current Android package visibility rules; handle unavailable or unlaunchable packages gracefully. Do not assume every app is navigable with a remote.
- D-pad directional focus, OK, Back/Home, focus restoration, accessibility labels, keyboard and mouse operation. Include a safe path to Android system Settings, installer and network even if the launcher crashes.
- No online recommendations, ad IDs, tracking SDKs, background update agents or network permissions. No root or silent install power. Prefer supported Android platform APIs.
- App install/update/uninstall uses the normal permission controller, Android package installer and user confirmation. Do not globally enable unknown sources. Expose ordinary App Info/settings.
- Kodi is installed from a verified official release if desired and can be launched like any other app. No auto-launch into Kodi by default. Official download: https://kodi.tv/download/android/

### Additional platform/API constraints confirmed 10 Dec 2026

- The new launcher needs a real `ACTION_MAIN` + `CATEGORY_HOME` activity and TV-compatible entry point; a `LEANBACK_LAUNCHER` entry **alone is not HOME**. Verify assignment using Android's supported default-Home/role flow on the actual box, and retain a route back to the OEM launcher until recovery is tested. Some vendor TV builds may restrict changing Home.
- Android 11+ package visibility filters app listings. Use `LauncherApps` / launcher intents and a narrowly declared `<queries>` policy where possible; do not add unrestricted `QUERY_ALL_PACKAGES` reflexively. Verify that ordinary phone apps *and* TV apps appear and can launch.
- F-Droid is genuinely account-free, but its regular UI may require pointer navigation on TV. Assess current TV-friendly F-Droid clients or store frontends without inheriting unmaintained installers. Aurora Store's own upstream documents anonymous-session feature limits and TV support; anonymous access can fail or change. The project cannot guarantee all Google Play titles without GMS, Google certification and sometimes Play Integrity/DRM.
- Android 11+ Storage Access Framework forbids selecting certain storage **roots**, including the root of volumes classified reliable and Downloads. The platform must still mount removable drives via `vold`; Kodi and a vetted file manager need distinct real-device access tests. Do not solve this by giving the Home launcher broad file-system permissions.
- Some community reports after the November firmware update describe **Play Protect uncertified** status as well as broken Wi-Fi. This is **not verified for this unit**. Add `Play Store > Settings > About > Play Protect certification` to the read-only hardware evidence checklist when Play is present; certification and whether DRM apps work must be observed, not assumed.
- **Firmware-first stop rule:** OEM recovery and user-signed AVB are device-dependent. AOSP documents *optional* user-settable root of trust, not a universal unlock method. If verified owner-controlled boot/recovery cannot be demonstrated, do not weaken secure boot or spend indefinitely on a ROM that cannot be safely used. A supported replacement device remains an explicit end state.

Primary references: https://developer.android.com/reference/android/content/pm/LauncherApps ; https://developer.android.com/training/package-visibility/declaring ; https://developer.android.com/training/data-storage/shared/documents-files ; https://source.android.com/docs/security/features/verifiedboot/device-state ; https://gitlab.com/AuroraOSS/AuroraStore .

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

**G1:** new `launcher/` app builds/test/lint; D-pad focus and All Apps; HOME/Back and recovery; optional Kodi opens/returns; settings; F-Droid installs a signed sample app without login; Aurora anonymous mode is attempted and any limitation documented; APK install/update/uninstall by user confirmation; ordinary non-TV APK appears and can be operated via optional pointer where necessary; no HOME INTERNET permission or unexpected traffic. Test emulator then real box. **Do not disable the OEM launcher until fallback is validated.**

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

### Regression isolation matrix (driver fix should be a consequence, not a guess)

| Observation | First likely layer to inspect | Evidence to collect |
|---|---|---|
| Wi-Fi toggle absent/turns itself off | Framework, Wi-Fi HAL service, missing WLAN device/driver | `dumpsys wifi`, init service status, relevant `logcat`, SELinux denials |
| WLAN PCI/bus device absent | Device-tree power/clock/PCIe, pinmux, board mismatch | `/sys/bus/pci/devices`, boot logs, regulators, exact PCB ID |
| Bus device exists but module cannot bind | `vendor_dlkm`/kernel ABI/signature/module dependencies | `uname -a`, `/proc/modules`, module `modinfo` when available, kernel log |
| Module loads but firmware request fails | Missing/wrong Realtek firmware/calibration/regulatory setup | Firmware load-path errors, hash/version, `vendor/odm` comparison |
| Interface exists but won't scan or associate | Driver/HAL/config/coexistence/SELinux | HAL and supplicant logs, `wlan0` state, 2.4/5 GHz isolated AP scan |
| Connects but no internet | DHCP, DNS, captive portal, network policy, clock | `dumpsys connectivity`, DNS and DHCP state; isolated network flow logs |

**Comparison order:** verified known-good build → `C1.3.5` remediation build → any corrected official build. Diff the changed kernel, `boot`/DTB, `vendor_dlkm`/modules, firmware files, HAL and init/SELinux together. A module present in the image is not proof it loads; a network icon is not proof Wi-Fi hardware works. Avoid grafting potentially vulnerable old `vendor` or `oem` partitions wholesale into a new image. Confirm firmware radio calibration is model/board specific.

**Practical first outcome:** if logs show a narrowly fixable missing firmware/module/configuration issue, write a targeted patch **for a safe nonpersistent test image only**, after G4 is met. If not, record the evidence and wait for an OEM signed fix or consider alternate hardware. No arbitrary driver compilation or model-cross-flashing.

### Repair order

1. **Prefer** a correctly signed, model/revision-matched official Wi-Fi fix, if it exists and has acceptable security evidence.
2. Verify an isolated driver/firmware/configuration fix is actually possible on this kernel and boot state.
3. If firmware rebuild feasible, integrate a proven matched WLAN kernel driver, firmware and Wi-Fi HAL into SimpleOS and test there.
4. Upstream Linux Realtek **rtw89** is a useful reference, **not** drop-in Android driver code. Driver choice depends on actual chipset and kernel ABI; inspect license, source integrity, module signatures and Android HAL requirements.
5. Maintain Bluetooth coexistence, calibration/NVRAM, 2.4/5 GHz, WPA2/WPA3 as device supports, suspend/resume, MAC persistence and lawful radio regulatory configuration.

**G3:** on a correctly identified unit and build, after five cold boots and standby/resume tests on isolated network: Wi-Fi enables, scans, authenticates, obtains IP/DNS, sustains transfer, reconnects after AP restart; no relevant kernel errors, and the corrected module/HAL identified in logs. Compare Ethernet baseline. A driver fix must not bring XCPE-era image components back. Failure leaves firmware work blocked, not assumed solved.

## 7. Stage 4 — Reverse-engineering and independent firmware feasibility

**Goal:** replace untrusted OEM system components with a minimal maintained Android platform, not indiscriminately reverse engineer every byte. Every RE effort needs a specific question and measurable outcome.

### Start with legally obtained artifacts and passive analysis

- Acquire exact-device legitimate factory and OTA images (current, known-good baseline and patched candidate where available). Record origin, integrity hashes, version, revision, signature and licensing.
- Offline unpack Amlogic image/update containers; identify GPT/dynamic super layout, boot/vendor_boot/dtbo/vbmeta, odm/oem/product/system/vendor partitions; inspect init rc, SELinux, app permissions, privileged APKs, kernel/DTB, Wi-Fi firmware/HAL and boot-chain metadata.
- Static audit for XCPE-like privileged packages, hidden installation code, autostart mechanisms and network endpoints. Specifically inspect `x.cpe`, `com.oemservice`, `com.abc.nexus`, `app_xcpe_preset`, `app_xcpe_ext_sign`, `com.oem.qa` and any OEM loader / self-installer chains; examine Google/Synthient indicators and the independent KM2 Plus research as **leads**, not signatures proving all variants. Validate exporter permissions and binder/content-provider access for vendor package installers, `com.sdt.ota` and `com.sdt.producttest` if present. A static export flag requires exploitability testing before being called exploitable; do not blindly disable OTA on the real box.
- Generate a documented inventory of proprietary components, their versions/licences/need and any alternatives. Distinguish Android **APK platform signer**, OTA **package signer**, AVB **vbmeta/boot signer**, immutable ROM and bootloader/TEE keys; one reused certificate does not prove private-key compromise, but it leaves an explicit trust dependency.
- Seek OEM kernel source/GPL obligations, Amlogic platform and board sources, CodeLinaro/AOSP reference trees, Skyworth board support packages, community device trees and CoreELEC documentation.
- Do **not** publish proprietary binaries, unique partitions or credentials in this repository; keep a local hash manifest and sanitized results.

### Feasibility checks before any device write

1. **Boot authority:** Is bootloader unlock permitted? Is a user AVB key supported? Can signed third-party images boot without weakening persistent device integrity?
2. **Recovery:** Can a failed boot be restored using a trusted, reproducible method? Is this independently demonstrated on the exact unit, preferably on external media or a spare test unit?
3. **Vendor support:** Can display/GPU, remote IR/Bluetooth, Ethernet, Wi-Fi, audio, USB, HDMI CEC, suspend/wake and Kodi hardware decoding work with audited or replaceable vendor pieces?
4. **Security:** Is a locked, owner-verifiable chain of trust using **our own** release keys and enforcing SELinux attainable? Can we **remove trust** in OEM platform apps/privileged installers while still running needed vendor blobs? If not, compare the actual threat tradeoff of an unlocked device versus the OEM build; do not describe 'unlocked and rootable' as inherently more secure. Signing an image with new keys is not equivalent to being able to enroll those keys into the hardware boot chain.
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
- Network analysis shows no unexpected background endpoints after clean boot and idle across cold boot, update, first-launch and app-install scenarios (IPv4 **and** IPv6; DNS, direct IP and TLS endpoints); allow only documented OS time/update checks if chosen. A quiet trace is necessary but not sufficient to prove safety.
- Kotlin launcher has no network permission or hidden services. Kodi and any add-on use separate appropriately bounded permissions.
- Latest feasible Android security patch support, dependency vulnerability review and update route are documented.
- Release hashes, signing, provenance, rollback image and recovery steps exist.
- The firmware can boot and restore after power loss, failed update and interrupted app upgrades, with no loss of device calibration.

### Security release evidence required before the word “clean” or “secure”

Document and verify **both** negative evidence (no known malicious components and no unexpected traffic) **and** positive controls (known privileged source, trusted updater, AVB state, patch provenance, SELinux, reproducible input manifest and rollback). A signed build is only as trustworthy as the signing authority, build pipeline and retained privileged binaries.

Maintain a **residual trust table**: boot ROM, bootloader, TEE, HDCP/DRM, codecs, GPU/video firmware, Wi-Fi radio, kernel HALs. For each: source, hash/version, signing authority, ability to audit/replace, exposed privilege, security updates and accepted risk. If a critical closed component remains unverifiable, state **reduced exposure**, not **malware-free**, and keep network isolation as appropriate.

Document what would falsify the security claim: formerly removed package reappears, vendor updater installs silent code, unexpected network service reappears, SELinux permissive state, AVB verification disabled, bootloader impossible to relock safely, or critical vendor blobs with no credible patch path. Any such failure blocks release and should trigger a stop/go review.

## 9. Validation matrix and acceptance gates

| Gate | Pass condition | Current status |
|---|---|---|
| R0 — repository safe | Baseline inspected, unrelated PR preserved, plan isolated | **Passed for inspection** |
| G0 — exact device inventory | Build/kernel/partitions/boot state, Wi-Fi ID, recovery candidate | **Unverified** |
| G0a — security/OTA evidence | Redacted per-build firmware manifests, hashes, exact variant matching, XCPE persistence/signing audit | **Unverified** |
| G1 — launcher/apps | Home and All Apps work; normal Android installer/settings; optional Kodi; vetted no-login app store | **Unverified** |
| G2 — stock audit | No unwanted ads with launcher, reversible package changes, measured network | **Unverified** |
| G3 — Wi-Fi | Reliable radio and network across reboot/resume, known driver/HAL root cause | **Unverified** |
| G4 — firmware feasibility | Authenticated third-party boot + reliable recovery without worsening security | **Unverified / hard stop for flashing** |
| G5 — AOSP functional | Display, remote, Ethernet, Wi-Fi, app installs/stores, USB/HDD mounting/filesystems, Kodi/media modes | **Unverified** |
| G6 — security | Owner-verifiable AVB or explicit no-go, SELinux, reviewed privileged blobs/signers, XCPE-removal evidence, bounded IPv4/IPv6 network traffic, patch/update/rollback | **Unverified** |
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
| Misidentifying YYC/HP4414 ordinary KM2 Plus OTA as Deluxe image | Destructive/wrong flash, lost boot or driver | Match **full build fingerprint and board** on actual box; catalogue images are *analysis only* until then |
| Irreversible partitions or calibration loss | Brick / no Wi-Fi / lost DRM keys | Backups and device-specific unbrick; stop if unavailable |
| Trusted execution environment and video blobs remain closed | Cannot prove complete OS trust | Inventory residual risk, don't claim total malware removal |
| OEM APK platform signer reused after XCPE removal | Previously privileged signer remains a trusted authority | Do not trust old signing key by default; distinguish APK/OTA/AVB keys, inspect privilege grants, consider independently controlled build keys |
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

**Local Qwen4 / Strata workflow:** Read repository [AGENTS.md](../../AGENTS.md), execute one verified task from [docs/LOCAL-LLM-HANDOVER.md](../LOCAL-LLM-HANDOVER.md), and keep evidence/statuses in [docs/WORKLOG.md](../WORKLOG.md). These files provide the compact self-contained task queue, safety rules and persistent notes; do not duplicate this 60k+ character research plan in new work logs. Start with E0 (local inventory) then L0 (independent launcher) or F0 (offline OTA evidence). Follow the V0 emulator gate before claiming app UI validation. No local model may infer or waive G4 hardware flashing requirements.

**Session A — no firmware writes**
1. Start from the current SimpleOS work branch/PR #2, inspect status, AGENTS.md if subsequently introduced, current docs/tests and open PRs; preserve all unrelated edits. Do not begin by restoring the retired player from main.
2. Gather G0 read-only ADB logs and board details from device on an isolated test network; sanitise artifacts. Record verified fact vs inference.
3. Acquire **offline** the exact-device, version-matched signed OTA as allowed and hash/inspect it; log publicly visible metadata separately from private firmware dumps. Compare November remediation and any newly released corrected build, including `oem/system/vendor_dlkm` and signing changes. Do not automatically update the box or assume ordinary KM2 Plus image is Deluxe-compatible.
4. Inspect the package-level XCPE installer chain, privileged APKs, signer certificates, exported services and measured IPv4/IPv6 traffic on the isolated network. Record clear **observed vs inferred** conclusions and residual risks.
5. Diagnose Wi-Fi with the regression matrix and record whether **driver, firmware, HAL or network** is actually failing. Separate the security-removal OTA from Wi-Fi correction builds.
6. Confirm whether user-trusted boot + recovery is realistic; document blocking evidence early.
7. Create the smallest independent `launcher/` project (new application ID) with All Apps/Store/Files/Settings plus optional Kodi; test normal installer, no-login store and D-pad. Do **not** restore any legacy media-player modules.
8. Add and execute focused launcher tests and its **new** CI build/lint only after code exists; review the exact diff and report Passed/Failed/Blocked/Unverified. The retired media-player CI is not a valid test for SimpleOS.
9. Add only **redacted** actual results to docs/hardware/ (no serials/MACs/firmware dumps) and update relevant roadmap only when work happens. Open narrow PR(s) for code, no automatic merging/deployment.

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
- Google Threat Intelligence Group, **Shutting the Door on the XCPE Botnet** (2 Nov 2026), primary attribution, stages and C2: https://cloud.google.com/blog/topics/threat-intelligence/shutting-the-door-on-the-xcpe-botnet
- Synthient, Videostrong XCPE research and **model-name caveat**: https://github.com/synthient/public-research/blob/main/2026/11/Videostrong/README.md
- **Independent image-level investigation of ordinary KM2 Plus (NOT Deluxe)**, XCPE paths, `C1.3.5` cleanup, persistent platform signer and remaining exposed components: https://github.com/javier3822007/xcpe-mecool-km2plus
- **OTA metadata lead** for `YYC` / `HP4414-MECOOL` `C1.3.5_20261111` (full A/B OTA, `wipe=true`, relevant partition list; labeled ordinary KM2 Plus): https://otachecker.com/ota/3011
- **Nology/MyBroadband distributor statement (6 Dec 2026)**, forced security remediation and their assurance (applies to tested models; do not transfer to Deluxe): https://mybroadband.co.za/news/security/681545-google-and-supplier-fixing-compromised-android-tv-boxes-that-are-popular-in-south-africa.html
- MECOOL official firmware download page, including a separate **Deluxe** download entry (link presence does not validate image): https://www.mecool.com/pages/android-tv-box-download
- MECOOL KM2 Plus Deluxe Android 14 announcement (previous build C1.2.7_20250822): https://www.mecool.com/blogs/news/mecool-km2-plus-deluxe-android-14-update
- MECOOL KM2 Plus Deluxe specifications: https://www.mecool.com/products/mecool-km2-plus-deluxe
- Android Open Source Project, Verified Boot: https://source.android.com/docs/security/features/verifiedboot
- Official Kodi Android download and installation: https://kodi.tv/download/android/ ; https://kodi.wiki/view/HOW-TO:Install_Kodi_for_Android
- AOSP overview and Google Mobile Services eligibility/licensing: https://source.android.com/docs/setup/about
- AOSP external USB storage: https://source.android.com/docs/core/storage ; https://source.android.com/docs/core/storage/config
- Android file manager/storage permissions: https://developer.android.com/training/data-storage/manage-all-files
- Android TV input/hardware compatibility: https://developer.android.com/training/tv/get-started/hardware
- Android LauncherApps/package-visibility rules: https://developer.android.com/reference/android/content/pm/LauncherApps ; https://developer.android.com/training/package-visibility/declaring
- Android 11+ SAF root restrictions: https://developer.android.com/training/data-storage/shared/documents-files
- User-settable AVB keys are optional, hardware-specific: https://source.android.com/docs/security/features/verifiedboot/device-state
- F-Droid: https://f-droid.org/
- Aurora Store and anonymous mode: https://gitlab.com/AuroraOSS/AuroraStore ; https://auroraoss.gitbook.io/wiki/troubleshooting-and-faqs/faqs/aurora-store
- Open Shelf TV app-store candidate: https://github.com/wingedpanther/openshelf

Secondary leads, **not proof for this unit**:
- KM2 Plus Deluxe hardware teardown (Eardatec module; verify module ID): https://www.ixbt.com/live/tv/mecool-km2-plus-delux-tv-boks-na-amlogic-s905x-j-s-wifi6-podderzhkoy-dolby-atmos-dolby-vision10-i-hdr10.html
- CoreELEC forum boot experiments: https://discourse.coreelec.org/t/coreelec-on-mecool-km2-plus-deluxe/50659
- Community 2026 **Deluxe** Wi-Fi failures, delayed fix and user-reported support communication (**unverified**): https://www.reddit.com/r/AndroidTV/comments/1y0llfb/mi_mecool_km2_plus_deluxe_ya_no_agarra_internet/
- MECOOL 20 Nov announcement (site content may not display in automated text view): https://www.mecool.com/blogs/news/mecool-firmware-update-announcement
- Community discussion distinguishing ordinary KM2 Plus from Deluxe: https://www.reddit.com/r/AndroidTV/comments/1y189j4/mecool_firmware_update_announcement/

### Open questions to resolve from real hardware

- Exact PCB revision, active build, boot state, Wi-Fi bus identifier, failing component and signed recovery image?
- Is secure user-controlled boot possible on this exact model?
- Can current AOSP run **ordinary Android apps, Kodi, safe USB/HDD mounts**, GPU/video decoding, HDMI CEC, audio and Wi-Fi without trusting OEM privileged software?
- Is the board worth sustaining with security updates, or is secure replacement hardware more economical?

## 13. Next decision

**Proceed now:** this branch retires legacy player code/CI; next, create a separate general-purpose Android launcher/app drawer, validate account-free stores and USB/HDD, and conduct **read-only** device/firmware investigation.  
**Deferred:** custom firmware writes, bootloader changes, root or destructive debloat until device inventory, recovery and secure boot feasibility gates are passed.

The **platform goal is conditional**, not a guarantee that this particular locked device can safely run custom firmware. Prefer an evidence-backed secure outcome over a dramatic but irreversible flash.
