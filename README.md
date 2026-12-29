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

## Bring-up stages

- [ ] Inventory the current YSL device tree, vendor tree, kernel, and proprietary blobs.
- [ ] Confirm Android 17 / LineageOS 24 source compatibility for each component.
- [ ] Establish the minimal device configuration and build environment.
- [ ] Build and boot a baseline image.
- [ ] Validate radio, calls, Wi-Fi, Bluetooth, audio, camera, sensors, charging, and storage.
- [ ] Evaluate the known-good YSL 4.19 kernel separately after the baseline is stable.

## Device-specific notes

- The device has been reported as using VNDK 28.
- The current partition arrangement has been described as dynamic-retrofit; verify the actual on-device layout before changing installer or partition logic.
- Treat the existing known-good kernel ZIP as a read-only reference unless an explicit change is requested.

## Status

Repository initialized. No device trees, vendor files, kernel sources, or ROM sources have been imported yet.
