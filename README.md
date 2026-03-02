# Totem RMK Firmware

[![Build UF2](https://github.com/rathod-sahaab/totem-rmk/actions/workflows/build_uf2.yml/badge.svg)](https://github.com/rathod-sahaab/totem-rmk/actions/workflows/build_uf2.yml)

This repository contains the custom [RMK](https://github.com/haobogu/rmk) firmware for the **Totem** keyboard, specifically tailored for the **Seeed Studio XIAO nRF52840**.

## Features

- **Split Wireless**: BLE connection between halves.
- **Vial Support**: On-the-fly keymap configuration via [vial.rocks](https://vial.rocks).
- **Xiao Optimized**: Correct battery ADC monitoring and bootloader offsets (0x27000) for Seeed XIAO nRF52840.
- **QWERTY Layout**: Standard layout with thumb keys mapped for Space, Enter, Backspace, and Tab.

## Current Configuration

- **Right Half**: Configured as the **Central** (connects to PC).
- **Left Half**: Configured as the **Peripheral** (connects to Right half).

## Build Instructions

This project uses **Nix** to provide a reproducible build environment with all necessary dependencies (including `libclang` for bindgen).

### 1. Enter Development Shell
If you have `direnv` installed:
```bash
direnv allow
```
Or manually:
```bash
nix develop
```

### 2. Build UF2 Files
Run the following command to compile both halves and generate UF2 files:
```bash
cargo make uf2 --release
```

The resulting files will be in the root directory:
- `rmk-central.uf2` (Flash to **Right** half)
- `rmk-peripheral.uf2` (Flash to **Left** half)

## Flashing

1. Connect your Totem via USB.
2. Double-tap the **Reset** button on the Xiao to enter bootloader mode (it will appear as a USB drive named `XIAO-SENSE`).
3. Drag and drop the corresponding `.uf2` file into the drive.
4. The Xiao will automatically reboot and start the firmware.

## Vial Configuration

1. Connect your keyboard via USB.
2. Open **[vial.rocks](https://vial.rocks/)** in a WebHID-compatible browser (Chrome/Edge).
3. Load the `vial.json` file provided in this repository if the keyboard is not automatically recognized.

## Notes

- **Battery Monitoring**: Pulls `P0.14` LOW to enable the hardware voltage divider on the Xiao.
- **Memory Layout**: Application starts at `0x27000` to preserve the factory XIAO bootloader.
