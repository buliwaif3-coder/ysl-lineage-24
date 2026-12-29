# LineageOS 24 for Xiaomi Redmi S2 (ysl)

Unofficial bring-up project for Xiaomi Redmi S2 / Redmi Y2 (codename: `ysl`).

## Target

- ROM: LineageOS 24
- Android: 17
- Device: Xiaomi Redmi S2 / Redmi Y2
- Platform: Qualcomm Snapdragon 450 (MSM8953 family)

## Project rules

1. Work in small, verifiable steps.
2. Keep known-good device files and kernel baselines unchanged until a tested replacement is available.
3. Record every source repository, branch, commit, patch, and build result.
4. Do not assume partition layout, vendor compatibility, or kernel compatibility; verify them on the device and against source files.
5. Bring up and boot the ROM baseline before integrating optional kernel changes.

## Source inventory (initial audit)

### YSL device tree

- Repository: [xiaomi-msm8953-devs/android_device_xiaomi_ysl](https://github.com/xiaomi-msm8953-devs/android_device_xiaomi_ysl)
- Audited branch: `lineage-22.2`
- Audited commit: `0803aed850bfa71c2558f14ea4e17fd187c87bce`
- Contains YSL product makefile, board configuration, proprietary file list, audio/camera configuration and fstab.
- Depends on `android_device_xiaomi_msm8953-common` and `android_kernel_xiaomi_msm8953`.

### MSM8953 common device tree

- Repository: [xiaomi-msm8953-devs/android_device_xiaomi_msm8953-common](https://github.com/xiaomi-msm8953-devs/android_device_xiaomi_msm8953-common)
- Audited branch: `lineage-22.2`
- Audited commit: `624551371f6d807349d6d013747ade1d9c643a20`
- Correct platform family for YSL (MSM8953); current branch is Android 15 generation, not a ready Android 17 tree.
- Board config currently sets `BOARD_VNDK_VERSION := current`; do not treat this as proof that the installed vendor is VNDK 28-compatible with Android 17.

### Kernel source

- Repository: [xiaomi-msm8953-devs/android_kernel_xiaomi_msm8953](https://github.com/xiaomi-msm8953-devs/android_kernel_xiaomi_msm8953)
- Audited branch: `lineage-22.2`
- Audited commit: `dcaf331bd84a5faf23b8641ff195e4833a5c47bc`
- YSL-specific config fragment exists at `arch/arm64/configs/xiaomi/ysl.config`.
- This is a reference kernel source, not a replacement for the user's known-good Golden Kernel.

### YSL proprietary vendor tree candidate

- Repository: [MiDoNaSR545/android_vendor_xiaomi_ysl](https://github.com/MiDoNaSR545/android_vendor_xiaomi_ysl)
- Audited branch: `r11.0`
- Audited commit: `fdf01d5df3b0a36b904ab43afd1f2cd0d81f3d17`
- Contains generated vendor makefiles and proprietary payload. Android 17 compatibility and blob provenance are not yet verified; do not import it as-is.

#### Vendor audit findings

- The audited commit message explicitly says the blobs were updated from **daisy V11.0.20.0.QDLMIXM**; the commit is dated July 2021. This is an old donor baseline, not a vendor package built for Android 17.
- The proprietary tree contains 1,358 files (about 364 MB of Git blob data). The generated copy list places 1,180 entries in `vendor`, 104 in `system_ext`, 33 in `system`, and 12 in `product`.
- The payload includes Qualcomm radio/IMS components (`qcrild`, IMS daemons, QtiTelephonyService, IMS framework libraries), camera stack/configuration, audio calibration, Bluetooth, GNSS, sensors, thermal and Wi-Fi components. These are essential device functions and must be checked as a connected dependency set, not copied selectively by filename alone.
- The vendor payload contains two GNSS HIDL manifest fragments: Android GNSS `@1.1`/`@2.1` and Qualcomm GNSS `@1.2` through `@4.0`. The inspected vendor tree does not provide a complete device-wide VINTF manifest by itself.
- `BoardConfigVendor.mk` is effectively empty; `Android.mk` is only a generated wrapper. The generated `Android.bp` declares several prebuilt libraries and apps, but does not establish Android 17 compatibility.
- The generated makefile copies substantial legacy proprietary content into `system` and `system_ext`. Android 17 build rules, linker namespaces, VINTF requirements, service availability, and ELF dependencies still need validation.
- No verified VNDK compatibility declaration or complete compatibility result was established from this repository audit. The user's reported installed VNDK 28 must be confirmed from the actual device/vendor image and evaluated separately against the Android 17 platform.
- **Decision:** keep this repository as a blob inventory/reference candidate only. Do not import the whole tree into the LOS 24 build yet. Next audit should identify the exact installed vendor image/build, inspect its VINTF and properties, then compare ELF dependencies and service interfaces against the Android 17 platform.

### Rejected as a direct common-tree donor

- [LineageOS/android_device_xiaomi_mithorium-common](https://github.com/LineageOS/android_device_xiaomi_mithorium-common/tree/lineage-24.0) is on LineageOS 24, but its board config targets **MSM8937**, kernel `msm8937`, and vendor path `mithorium-common`.
- It is not the YSL MSM8953 platform. Its files must not be copied as a YSL common tree merely because the chipset family names look similar.

### Android 17 source gap

The initial repository/branch audit found no `lineage-24.0` branch for the YSL device tree, MSM8953 common tree, or the audited MSM8953 kernel repository. Android 17 support therefore requires a deliberate forward-port; it is not an existing branch checkout.

## Bring-up stages

- [x] Initial inventory of candidate YSL device tree, common tree, kernel, and vendor repositories.
- [x] First static audit of the YSL vendor candidate and its blob provenance.
- [ ] Audit Android 17 framework requirements against YSL's Android 15 device configuration and proprietary blobs.
- [ ] Confirm installed vendor/VNDK compatibility and actual dynamic-retrofit partition layout.
- [ ] Establish the minimal device configuration and build environment.
- [ ] Build and boot a baseline image.
- [ ] Validate radio, calls, Wi-Fi, Bluetooth, audio, camera, sensors, charging, and storage.
- [ ] Evaluate the known-good YSL 4.19 kernel separately after the baseline is stable.

## Device-specific notes

- The device has been reported as using VNDK 28.
- The current partition arrangement has been described as dynamic-retrofit; verify the actual on-device layout before changing installer or partition logic.
- Treat the existing known-good kernel ZIP as a read-only reference unless an explicit change is requested.

## Status

Initial source audit and first static vendor audit recorded. No device trees, vendor files, kernel sources, or ROM sources have been imported into this repository yet.
