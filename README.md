# ASUS VivoBook AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS VivoBook AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS VivoBook 16X M1603QA** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-VivoBook-AMD-Hackintosh-EFI/releases/download/latest/ASUS-VivoBook-16X-M1603QA-EFI.7z) · [Details](https://ocboot.com/asus-vivobook-16x-m1603qa-efi/) |
| **ASUS VivoBook M413IA** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-VivoBook-AMD-Hackintosh-EFI/releases/download/latest/ASUS-VivoBook-M413IA-EFI.7z) · [Details](https://ocboot.com/asus-vivobook-m413ia-efi/) |
| **ASUS VivoBook Pro 14X M7400QC** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-VivoBook-AMD-Hackintosh-EFI/releases/download/latest/ASUS-VivoBook-Pro-14X-M7400QC-EFI.7z) · [Details](https://ocboot.com/asus-vivobook-pro-14x-m7400qc-efi/) |
| **ASUS VivoBook X412DA V4000DA Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-VivoBook-AMD-Hackintosh-EFI/releases/download/latest/ASUS-VivoBook-X412DA-V4000DA-Ryzen-EFI.7z) · [Details](https://ocboot.com/asus-vivobook-x412da-v4000da-efi/) |
| **ASUS VivoBook X513UA** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-VivoBook-AMD-Hackintosh-EFI/releases/download/latest/ASUS-VivoBook-X513UA-EFI.7z) · [Details](https://ocboot.com/asus-vivobook-x513ua-efi/) |

## Model Notes & BIOS Settings

### ASUS VivoBook 16X M1603QA

ASUS VivoBook 16X (M1603QA, AMD Cezanne platform, R7-5800H) Hackintosh, Ventura.

Notes:

This unit was upgraded to a Broadcom BCM94360Z wireless card; Ventura 13 is the best choice.

### ASUS VivoBook M413IA

ASUS VivoBook M413IA (AMD Renoir platform, R5-4500U) Hackintosh, Sonoma 14.4. Intel AX200 wireless card works.

### ASUS VivoBook Pro 14X M7400QC

ASUS VivoBook Pro 14X (M7400QC, AMD Cezanne platform, R7-5800H + RTX 3050) Hackintosh, Ventura.

If this model has an OLED screen, enabling High Dynamic Range (HDR) in System Settings > Displays may cause screen flickering; keeping it off is recommended.

Compatible with R9-5900HX, R7-5800H, and R5-5600H variants; there is no onboard Ethernet port, so use a USB Ethernet adapter if wired networking is required.

### ASUS VivoBook X412DA V4000DA Ryzen

Universal for F412DA / A412DA / R424DA.

### ASUS VivoBook X513UA

ASUS VivoBook X513UA (AMD Lucienne platform, R7-5700U) Hackintosh, Ventura 13.7.

Notes:

- Audio does not work after rebooting from Windows into macOS; you must shut down and cold-boot directly into macOS for sound to work.
- Ventura 13 is recommended; the bootloader also supports Sonoma and Sequoia.

The M513 has an OLED display and cannot use native system brightness controls; please use third-party brightness control software.

Microphone is not supported.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-VivoBook-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
