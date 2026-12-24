
# EverpalCustomRoms

Unofficial Android builds for Xiaomi's unified `everpal` device family.

## ZeroOne OS 17 Classic

![Android](https://img.shields.io/badge/Android-17-3DDC84?logo=android&logoColor=white)
![Build](https://img.shields.io/badge/Build-Unofficial-orange)
![Device](https://img.shields.io/badge/Device-Everpal-blue)

| Build Information | Details |
| --- | --- |
| ROM | ZeroOne OS 17 Classic |
| Android Version | Android 17 |
| Build Date | 24 December 2026 |
| Build Type | Unofficial |

**Tested on Redmi Note 11T 5G.**

## Downloads

| File | Size | Download |
| --- | --- | --- |
| ROM ZIP | 2.79 GiB | [Download](https://drive.google.com/file/d/15bhLxGkH9_szNx7Z-gWKLFzKZZTPUzcP/view?usp=drive_link) |
| Boot Image / Recovery | 128 MiB | [Download](https://drive.google.com/file/d/1EUgdTJ3h9wHqheFfR2FlQkat9SuFyKvv/view?usp=drive_link) |

[Download Folder](https://drive.google.com/drive/folders/1NW2wZZaeIvzCrsRCrwijuEs1bH68wXG1?usp=drive_link)

<details>
<summary>SHA-256 Checksums</summary>

### ROM ZIP

```text
d0f55a58d336b4333a8221991a8a83074c1cfc56ecd0e9c29b7c8b501da97367
```

### boot.img

```text
4f4e01a7817aad0d14559767e28e1b65f378489431d5cdcb28932432df3790da
```

</details>

## Important Notes

> [!IMPORTANT]
> This build reports a locked bootloader and green Verified Boot status regardless of the actual bootloader state.
>
> Vendor security patch level: 1 February 2024.

> [!WARNING]
> A clean installation will erase all applications, accounts and internal storage. Back up your important data before proceeding.
>
> Make sure your bootloader is unlocked before flashing.

## Installation Guide

### Requirements

- Unlocked bootloader
- PC with ADB and Fastboot
- USB data cable
- [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- Downloaded ROM ZIP and `boot.img`

### 1. Flash Recovery

Boot your device into Fastboot mode and connect it to your PC.

Flash the provided boot image:

```bash
fastboot flash boot boot.img
```

Reboot into recovery:

```bash
fastboot reboot recovery
```

If the matching recovery is already installed, skip flashing the boot image.

### 2. Install the ROM

In recovery, select:

**Install update → ADB Sideload**

Run the following command on your PC:

```bash
adb sideload file.zip
```

Replace `file.zip` with the name of your downloaded ROM ZIP.

Wait until the installation completes successfully. If recovery reports an installation error, stop before proceeding.

### 3. Format Data

In recovery, select:

**Factory reset → Format data/factory reset**

Confirm and wait until the data wipe is complete.

### 4. Reboot System

Select **Reboot system now**.

The first boot may take several minutes.

## Credits

Special thanks to the developers and maintainers of the sources used to build this ROM:

- **[Addster09](https://github.com/Addster09)**
  - [Everpal Device Tree](https://github.com/Addster09/device_xiaomi_everpal)
  - [Everpal Vendor Tree](https://github.com/Addster09/vendor_xiaomi_everpal)
  - [Xiaomi MT6833 Kernel](https://github.com/Addster09/android_kernel_xiaomi_mt6833)
- **[techyminati](https://github.com/techyminati)**
  - [MediaTek IMS](https://github.com/techyminati/android_vendor_mediatek_ims)
- **[LineageOS](https://github.com/LineageOS)**
  - [MediaTek SEPolicy](https://github.com/LineageOS/android_device_mediatek_sepolicy_vndr/tree/lineage-24.0)
  - [MediaTek Hardware](https://github.com/LineageOS/android_hardware_mediatek/tree/lineage-24.0)
  - [Xiaomi Hardware](https://github.com/LineageOS/android_hardware_xiaomi/tree/lineage-24.0)
- ZeroOne OS developers and contributors
- Android Open Source Project (AOSP)
- All upstream developers and open-source contributors.

All credits belong to their respective developers, maintainers and contributors.

## Disclaimer

This is an unofficial custom ROM build provided as-is.

Flash at your own risk. I am not responsible for bricked devices, data loss or any other issues caused by installing or using this ROM.

---

Built with ❤️ for the Everpal community.
