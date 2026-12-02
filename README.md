# android-adb — Xiaomi MediaTek rescue, root & LineageOS GSI notes

Local workspace / notes for diagnosing, recovering, rooting, and installing a custom GSI on a Xiaomi MediaTek phone over USB (`adb` / `fastboot` / MTKClient).

This document summarizes **what the project is about**, **what workflows were used**, and **important legal / safety warnings**. It is a reference log — not a guarantee that the same steps will work on every unit.

> **Public-repo note:** Device serial numbers, account IDs, and personal dumps are intentionally omitted. Do **not** commit raw `super`/`userdata` dumps, logs with `adb devices -l` output, or `hwparam`-style device files to a public remote.

---

## Target device class (this project)

| Item | Value |
|------|--------|
| Example model | Redmi-series **220743FI** |
| Codename family | `snow` (related `ice`-family labels also appear in tooling) |
| SoC | MediaTek **MT6761** |
| Example stock build | MIUI / Android 12 — `V13.0.24.0.SGMMIXM` |
| Partition style | A/B, dynamic `super`, Virtual A/B |
| CPU ABI | `armeabi-v7a` (32-bit userspace, 64-bit binder → GSI type **`a64`**) |
| Bootloader | Must be **unlocked** for these procedures |

**End state after this work:** permanent **LineageOS 19.1 GSI** (`lineage-19.1-20250606-UNOFFICIAL-a64_bvN`), not DSU. Stock **vendor** retained; **product** removed from `super` to fit the GSI. Stock Xiaomi **boot** + disabled **vbmeta**. An MI splash logo may still appear at power-on (bootloader/logo), which does **not** mean MIUI is still installed.

---

## What this repo is for

- Holding or documenting tooling: platform-tools (`adb` / `fastboot`), MTKClient, Magisk helpers, and image workflows under `downloads/` (keep large binaries **out** of git — see `.gitignore`)
- Recording recovery / flash workflows that were validated on one MediaTek Xiaomi unit
- Reminding future-you which images are safe vs dangerous

Typical layout (local only; many paths are gitignored):

```text
downloads/platform-tools/          # adb, fastboot
downloads/mtkclient/ + mtk-venv/   # BROM / MediaTek client (venv gitignored)
downloads/super_work/              # dumped & rebuilt super / boot (gitignored images)
downloads/tools/android-tools-static/  # lpunpack, lpmake, img2simg, …
downloads/Magisk-*.apk
downloads/lineage-19.1-…a64_bvN.img
downloads/vbmeta_disable_both.img
```

---

## Problem → solution summary

### 1. Connectivity & unlock
- Confirmed USB modes: normal ADB, fastboot (MediaTek `0e8d:201c`), BROM (`0e8d:0003`)
- Bootloader unlock required before Magisk / GSI flashes
- OEM unlocking in Developer options + vendor unlock tooling may be required while still locked

### 2. Early custom GSI attempt → MI logo bootloop
- Flashed / rebuilt `super` with Lineage `a64_bvN` and disabled verification
- Device entered persistent **MI logo reboot loop**
- `fastbootd` was unreliable on this unit; recovery relied on **fastboot** and **BROM/MTKClient**
- Restored from **device-dumped** stock images (not zero-filled extracts from broken ROM parsing)

### 3. Stock recovery & clean userdata
- Restored known-good stock `boot` / `super` dumps; flashed vbmeta with verity/verification disabled
- Factory wipe (`fastboot -w`, erase `metadata` / related) for a clean first boot
- Phone returned to stock MIUI setup and was usable again

### 4. Magisk / root
- **Magisk 31.x** (host-patched boot): daemon could start but **preinit** storage issues were common; root from shell was unreliable; contributed to later instability
- **Magisk 23.x** + a patched boot that **matched this phone’s stock MediaTek / Android 12 boot**: root verified successfully
- **Incompatible patches:** Magisk output built from a **Qualcomm / old Android 7.x** `boot.img` must never be flashed on MT6761 devices (wrong cmdline / header)

### 5. LineageOS — safe test then permanent install
- **DSU (Dynamic System Update)** install of the same Lineage GSI succeeded after:
  - piping the image into `gsi_tool install` (SELinux can block reads from `/data/local/tmp`)
  - using **stock boot** (a Magisk-patched boot blocked DSU boot and fell back to MIUI)
- Permanent install: rebuilt `super` with `lpmake`:
  - `system_*` = Lineage GSI (~1.47 GiB)
  - `vendor_*` = dumped stock vendor
  - **no `product`** (GSI larger than the original `system` slice alone)
  - Virtual A/B flags preserved
- Flashed rebuilt `super` + stock boot + disabled vbmeta; wiped userdata
- Confirmed permanent Lineage (`gsi_tool` status `normal`, not DSU “running”)

### 6. Apps on Lineage
- Aurora Store installed via `adb install` (no privileged Google stack required for basic APK installs)

---

## Important technical lessons

1. **GSI naming:** this device class needs **`a64`**, not `arm64`. `bvN` = vanilla, **no** built-in SU / no GApps.
2. **Size:** a ~1.5 GiB GSI will not fit in an ~892 MiB `system` logical partition without deleting/shrinking `product` (or using DSU).
3. **MI logo on Lineage boot is normal** if bootloader/logo/stock boot splash were not replaced.
4. **Never flash:**
   - TWRP / boot images for unrelated devices (e.g. **`tissot`** / Qualcomm Mi A1)
   - Magisk-patched boots whose cmdline is `qcom` / ancient Android releases
   - All-zero “extracted” partition files from failed ZIP/payload parsing
5. Prefer **dumps taken from the same device** over guessed ROM extracts.
6. Magisk **31** preinit can be fragile on some MTK layouts; an older Magisk that matches a correctly patched boot may work better.
7. DSU and Magisk-patched boot can conflict — use stock boot for DSU tests.

---

## Key artifacts (keep private / gitignored)

| Artifact (local) | Role |
|------------------|------|
| `super_work/boot_a.img` | Known-good stock boot dump |
| `super_work/super_stock*.img` | Stock `super` dump / restore |
| `super_work/super_lineage*.img` | Permanent Lineage `super` rebuild |
| `super_work/unpacked/vendor_a.img` | Stock vendor used in Lineage `super` |
| `vbmeta_disable_both.img` | AVB flags: disable verity + verification |
| Lineage `a64_bvN` GSI image | System image for DSU / permanent install |
| Magisk APKs + patched boots | Root tooling (verify compatibility before flash) |
| `mtkclient/` + local venv | BROM tooling |
| `platform-tools/` | Google adb/fastboot |

Obtain GSIs/APKs from upstream projects; do not publish copyrighted full stock ROMs or personal partition dumps.

---

## Optional follow-ups

- Re-root Lineage with Magisk (patch a matching boot, flash, keep vbmeta disabled)
- Add GApps / MicroG if Play services are required (`bvN` has none)
- Cosmetic: replace splash/`logo` so the MI logo is not shown at power-on

---

## Legal, warranty, and safety disclaimer

**READ BEFORE REUSING ANY PROCEDURE DESCRIBED HERE.**

### Warranty and manufacturer support
- Unlocking the bootloader, flashing custom images, disabling AVB/verity, installing Magisk, or installing unofficial ROMs/GSIs **typically voids or limits manufacturer and seller warranty** and may make official repair/support unavailable.
- Xiaomi / carriers / retailers are under **no obligation** to repair devices modified this way, including soft-bricks or hardware faults that appear after modification.

### Unofficial software
- LineageOS images referenced here are **UNOFFICIAL** community/GSI builds. They are **not** endorsed by Xiaomi or as official LineageOS device releases for this model.
- Magisk, Aurora Store, TWRP apps, MTKClient, and similar tools are third-party software. Use only from sources you trust.

### Risk of data loss and device damage
- These procedures can **wipe userdata**, remove screen locks, and rewrite critical partitions (`boot`, `super`, `vbmeta`, `metadata`, etc.).
- Mistakes, wrong images, power loss mid-flash, or bad cables can cause **bootloops, soft-brick, or hard-brick**.
- Keep known-good dumps offline and a way to enter **fastboot** / **BROM**. There is **no guarantee** of recovery on every failure.

### Legal and compliance
- You are responsible for complying with local law, including export rules, circumvention laws, and terms of service for apps/accounts you use on a modified device.
- Do **not** use these techniques on devices you do not own or are not authorized to modify.
- Bypassing locks or FRP on phones you do not own may be illegal.
- Banking, DRM, Play Integrity / SafetyNet-style checks often **fail** on unlocked, rooted, or GSI devices; that is expected.

### Privacy (public GitHub)
- Do not publish device **serial numbers**, IMEIs, Mi account identifiers, `adb` authorization keys, or userdata dumps.
- Partition images dumped from a personal phone can contain residual identifiers — keep them private.
- Sanitize logs (`adb devices -l`, GPT dumps, etc.) before committing.

### No warranty of this repository
- Materials here are provided **AS IS**, without warranty of any kind, express or implied, including merchantability or fitness for a particular purpose.
- Contributors accept **no liability** for loss of data, device damage, account bans, security incidents, or legal consequences arising from use of these notes or files.
- By using this repository you acknowledge the risks and proceed **at your own risk**.

### Safety recommendations
- Work only on a device you own, with battery charged and a reliable USB connection.
- Verify image identity (cmdline, header version, OS version, SoC family) **before** every flash.
- Prefer DSU to test a GSI before permanently rewriting `super`.
- Re-lock the bootloader only with fully stock, matching signed firmware — re-locking with custom/disabled vbmeta can brick the device.

---

## Changelog (high level)

| Phase | Outcome |
|-------|---------|
| Detect / unlock / tooling | ADB, fastboot, MTKClient ready; bootloader unlocked |
| First GSI into `super` | Bootloop; restored from dumps |
| Stock restore + wipe | MIUI usable again |
| Magisk 31 | Incomplete / unstable on this device class |
| Magisk 23 + matching boot | Root OK on MIUI |
| Lineage via DSU | Confirmed GSI boots (stock boot required) |
| Permanent Lineage `super` | MIUI replaced; Lineage as daily driver |
| Aurora Store | Installed on Lineage |

---

*Sanitized for public publication. Device-unique identifiers removed.*
