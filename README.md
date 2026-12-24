# EverpalCustomRoms

Unofficial Android builds for Xiaomi’s unified `everpal` device family.

## ZeroOne OS 17 Classic

**24 December 2026** · Android 17 · Unofficial test build

| Download | Size |
| --- | ---: |
| [ROM ZIP](https://drive.google.com/file/d/15bhLxGkH9_szNx7Z-gWKLFzKZZTPUzcP/view?usp=drive_link) | 2.79 GiB |
| [Boot image and recovery](https://drive.google.com/file/d/1EUgdTJ3h9wHqheFfR2FlQkat9SuFyKvv/view?usp=drive_link) | 128 MiB |

[Google Drive folder](https://drive.google.com/drive/folders/1NW2wZZaeIvzCrsRCrwijuEs1bH68wXG1?usp=drive_link) · [Report an issue](https://github.com/parthibanxd/EverpalCustomRoms/issues)

<details>
<summary>SHA-256 checksums</summary>

```text
d0f55a58d336b4333a8221991a8a83074c1cfc56ecd0e9c29b7c8b501da97367  ZeroOne-v17-20261224-everpal-UNOFFICIAL-Classic.zip
4f4e01a7817aad0d14559767e28e1b65f378489431d5cdcb28932432df3790da  boot.img
```

</details>

## Devices

| Device codename | Status |
| --- | --- |
| `evergo` | Clean install and first boot tested on the Redmi Note 11T 5G |
| `evergreen` | Untested |
| `opal` | Untested |

> [!IMPORTANT]
> This build reports a locked bootloader and green Verified Boot status regardless of the actual lock state. The vendor security patch level is 1 February 2024.

## Installation

These steps cover a clean install on the Redmi Note 11T 5G (`evergo`).

> [!WARNING]
> Formatting data erases apps, accounts and internal storage. Back up your files to another device before you start.

### 1. Check the device and files

Use an unlocked bootloader, a reliable USB data cable and the latest [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools). Download the [ROM ZIP and `boot.img`](https://drive.google.com/drive/folders/1NW2wZZaeIvzCrsRCrwijuEs1bH68wXG1?usp=drive_link) and compare their SHA-256 hashes with the values above. Stop if either hash differs.

Boot into fastboot and check the device codename.

```sh
fastboot getvar product
```

Continue only if the result is `evergo`.

### 2. Start recovery

ZeroOne recovery is included in `boot.img`. If the release requires a new recovery, flash its matching boot image first.

```sh
fastboot flash boot boot.img
fastboot reboot recovery
```

If the matching recovery is already installed, skip the flash command.

### 3. Install the ROM

In recovery, select **Install update → ADB Sideload**. When prompted, run this command from the download folder.

```sh
adb sideload ZeroOne-v17-20261224-everpal-UNOFFICIAL-Classic.zip
```

Wait for **Install completed with status 0** on the phone. If the transfer fails or recovery reports an error, stop before formatting or rebooting.

### 4. Complete the clean install

Choose **No** if recovery offers to reboot for additional packages. Select **Factory reset → Format data/factory reset** and confirm. Once recovery reports **Data wipe complete**, select **Reboot system now**.

## Updates

This build is available for manual installation only. The [OTA feed](everpal.json) has no published updates.

## Bug reports

Include the device codename, build date, installation method and steps to reproduce. Remove personal information and device identifiers from logs and screenshots.

Installation guide inspired by [Addster09/EverpalCustomRoms](https://github.com/Addster09/EverpalCustomRoms).
