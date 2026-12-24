# EverpalCustomRoms

Unofficial Android builds for Xiaomi’s unified `everpal` device family.

## ZeroOne OS 17

| Device codename | Status |
| --- | --- |
| `evergo` | Clean install and first boot tested on the Redmi Note 11T 5G |
| `evergreen` | Untested |
| `opal` | Untested |

The Classic build is in private testing. No public download or OTA update is available yet.

[Releases](https://github.com/parthibanxd/EverpalCustomRoms/releases) · [Report an issue](https://github.com/parthibanxd/EverpalCustomRoms/issues)

## Installation

These steps cover a clean install on `evergo`. Follow the firmware requirements and device list in the release notes for your build.

> [!WARNING]
> Formatting data erases apps, accounts and internal storage. Back up your files to another device before you start.

### 1. Check the device and files

Use an unlocked bootloader, a reliable USB data cable and the latest [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools). Download the ROM ZIP, `boot.img` and `SHA256SUMS` from the same release. Verify both files against the published checksums.

Boot into fastboot and check the device codename.

```sh
fastboot getvar product
```

Continue only if the result is `evergo` and the release lists your model.

### 2. Start recovery

ZeroOne recovery is included in `boot.img`. If the release requires a new recovery, flash its matching boot image first.

```sh
fastboot flash boot boot.img
fastboot reboot recovery
```

If the matching recovery is already installed, skip the flash command.

### 3. Install the ROM

In recovery, select **Install update → ADB Sideload**. Once the phone prompts you to send the package, replace `filename.zip` with the downloaded ZIP name and run the command below.

```sh
adb sideload filename.zip
```

Wait for **Install completed with status 0** on the phone. If the transfer fails or recovery reports an error, stop before formatting or rebooting.

### 4. Complete the clean install

Choose **No** if recovery offers to reboot for additional packages. Select **Factory reset → Format data/factory reset** and confirm. Once recovery reports **Data wipe complete**, select **Reboot system now**.

## Updates

For an existing ZeroOne installation, check the release notes for the supported upgrade path before flashing. The [OTA feed](everpal.json) stays empty until a verified build is published.

## Bug reports

Include the device codename, build date, installation method and steps to reproduce. Remove personal information and device identifiers from logs and screenshots.

Installation guide inspired by [Addster09/EverpalCustomRoms](https://github.com/Addster09/EverpalCustomRoms).
