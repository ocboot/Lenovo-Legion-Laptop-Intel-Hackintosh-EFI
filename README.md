# Lenovo Legion Laptop Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Legion Laptop Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Legion 14 14ISE 14IF Gaming 80N8** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-14-14ISE-14IF-Gaming-80N8-EFI.7z) · [Details](https://ocboot.com/lenovo-14-14ise-14if-gaming-80n8-efi/) |
| **Lenovo Legion 15 Rescuer 15ISK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-15-Rescuer-15ISK-EFI.7z) · [Details](https://ocboot.com/lenovo-15-rescuer-15isk-efi/) |
| **Lenovo Legion R720** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-R720-EFI.7z) · [Details](https://ocboot.com/lenovo-r720-efi/) |
| **Lenovo Legion Y7000 Y7000P Y9000K 2018 2019 Y530 Y540 Y545 Y730 Y740** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-Y7000-Y7000P-Y9000K-2018-2019-Y530-Y540-Y545-Y730-Y740-EFI.7z) · [Details](https://ocboot.com/lenovo-legion-y7000-y540-y740-2018-2019-efi/) |
| **Lenovo Legion Y9000X 2020** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-Y9000X-2020-EFI.7z) · [Details](https://ocboot.com/lenovo-y9000x-2020-efi/) |

## Model Notes & BIOS Settings

### Lenovo Legion 14 14ISE 14IF Gaming 80N8

Lenovo Legion Gaming 80N8 (4th Gen Haswell, i7-4720HQ + GTX 960M, early Legion model) Hackintosh running Big Sur 11.7.10.

Notes: 4th Gen CPU iGPU; the dGPU is unsupported. Maximum supported macOS version is Big Sur 11.

### Lenovo Legion 15 Rescuer 15ISK

EFI supports up to macOS Monterey 12.

### Lenovo Legion R720

Lenovo Legion R720-15IKBN (7th Gen Kaby Lake-H, i5-7300HQ) Hackintosh; almost everything works.

In BIOS, set SATA mode to AHCI and disable Secure Boot.

This EFI also supports Sonoma 14 and above, though Ventura 13 is recommended.

Lenovo Rescuer R720-15IKB & R720-15IKBN & Legion Y520-15IKBN.

### Lenovo Legion Y7000 Y7000P Y9000K 2018 2019 Y530 Y540 Y545 Y730 Y740

Supports Y7000, Y7000P, Y9000K (2018, 2019), Y530, Y540, Y545, Y730, and Y740.

First use `Insyde_Advanced_Settings_Tools` to adjust BIOS settings such as DVMT and CFG Lock.

DPTF in BIOS MUST be set to Disabled! Otherwise, the fans will spin at full speed and the laptop will automatically shut down after booting into macOS!

The default `config.plist` is for 8th/9th Gen; for 10th Gen, use `config-10th.plist` (rename it to `config.plist`).

### Lenovo Legion Y9000X 2020

i5-9300H, i7-9750H, i9-9880H, i9-9980HK.

BIOS version CTEC20WW has the best compatibility; upgrading or downgrading to this version is recommended (enable BIOS BACK FLASH in BIOS first).

USB port mapping is already configured—no need to remap, works out of the box.

The stock SSD is typically a Samsung PM981, which is unsupported, so a second SSD was added for the installation. Since it's unknown whether you've replaced the stock SSD, blocking the Samsung PM981 is not enabled by default in this EFI; if needed, enable `SSDT-DPM981.aml` under ACPI in `config.plist`.

Requires `Insyde_Advanced_Settings_Tools` to disable CFG Lock, set DVMT to 64MB, and disable Thunderbolt features.

Same as Legion S740-15IRH.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Legion-Laptop-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
