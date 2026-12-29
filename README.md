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

### Rejected as a direct common-tree donor

- [LineageOS/android_device_xiaomi_mithorium-common](https://github.com/LineageOS/android_device_xiaomi_mithorium-common/tree/lineage-24.0) is on LineageOS 24, but its board config targets **MSM8937**, kernel `msm8937`, and vendor path `mithorium-common`.
- It is not the YSL MSM8953 platform. Its files must not be copied as a YSL common tree merely because the chipset family names look similar.

### Android 17 source gap

The initial repository/branch audit found no `lineage-24.0` branch for the YSL device tree, MSM8953 common tree, or the audited MSM8953 kernel repository. Android 17 support therefore requires a deliberate forward-port; it is not an existing branch checkout.

## Bring-up stages

- [x] Initial inventory of candidate YSL device tree, common tree, kernel, and vendor repositories.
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

Initial source audit recorded. No device trees, vendor files, kernel sources, or ROM sources have been imported into this repository yet.
