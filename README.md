# Installing LineageOS on a Lenovo Tab 4 10 (TB-X304L) in 2026

> 📦 **This guide has moved** to [device-revival-guides](https://github.com/konsnos/device-revival-guides/tree/main/lenovo-tab4-10-lineageos). This repo is archived and no longer updated.

> 🤖 This guide was written with Claude Opus 5.5, based on a real install session.

A step-by-step log of replacing the stock Android 8.1 on a **Lenovo Tab 4 10 (TB-X304L, LTE)** with **LineageOS 17.1 (Android 10)**. Every step was done from a Windows 11 PC with `adb` and `fastboot`. The guide also covers the problems I hit and how each one was fixed.

The aim was to be **as safe as possible**: back everything up, keep a way back to the factory software, and check every file before flashing it. The result: the tablet runs noticeably faster, and Wi-Fi, Bluetooth, camera and GPS all work.

The two biggest gotchas:

- **Pitch Black Recovery** is the recovery other X304L owners recommend for this ROM, and its download links are **dead**. The TWRP 3.4.0 build still works if you format data the right way. See [Step 10](#step-10--format-data).
- `fastboot flashing unlock` is refused. This tablet wants **`fastboot oem unlock-go`**. See [Step 8](#step-8--unlock-the-bootloader).

> ⚠️ **At your own risk.** Unlocking the bootloader **erases the tablet**. Installing a custom ROM can go wrong. Everything here was reversible because of the rescue copy made in Step 5. Don't skip that step.

## At a glance

| | Before | After |
|---|---|---|
| OS | Stock Android 8.1.0 (`TB-X304L_S001017_190709_ROW`) | LineageOS 17.1 (Android 10), unofficial build `17.1-20210408` |
| Security patch | 5 July 2019 | 5 January 2021 |
| Bootloader | Locked | Unlocked (must **stay** unlocked) |
| Recovery | Stock | TWRP 3.4.0 |
| Google apps | Yes | None (my choice: F-Droid / Aurora Store instead) |

## Contents

0. [What you need](#step-0--what-you-need)
1. [Identify the device](#step-1--identify-the-device)
2. [Back up the tablet](#step-2--back-up-the-tablet)
3. [Choose the ROM (and why it's unofficial)](#step-3--choose-the-rom-and-why-its-unofficial)
4. [Install the fastboot driver on Windows](#step-4--install-the-fastboot-driver-on-windows)
5. [Save a rescue copy of the stock firmware](#step-5--save-a-rescue-copy-of-the-stock-firmware)
6. [Download and verify the install files](#step-6--download-and-verify-the-install-files)
7. [Remove your Google account](#step-7--remove-your-google-account)
8. [Unlock the bootloader](#step-8--unlock-the-bootloader)
9. [Flash TWRP and boot straight into it](#step-9--flash-twrp-and-boot-straight-into-it)
10. [Format Data](#step-10--format-data)
11. [Install LineageOS](#step-11--install-lineageos)
12. [First boot and checks](#step-12--first-boot-and-checks)
13. [After the install](#step-13--after-the-install)
14. [Going back to stock](#going-back-to-stock)
15. [Troubleshooting summary](#troubleshooting-summary)
16. [Credits and links](#credits-and-links)

---

## Step 0 — What you need

- A Windows PC with **Android SDK Platform-Tools** (`adb.exe` and `fastboot.exe`) on the `PATH`. I used the copy in `%LOCALAPPDATA%\Android\Sdk\platform-tools`.
- A USB cable that carries data, not just charge.
- About **7 GB** of free disk space: the backup (~1 GB), the stock firmware (~4.3 GB) and the ROM (~0.6 GB).
- The tablet charged above 50%. Mine was at 97%.
- On the tablet: **Settings → About tablet → tap Build number 7 times**, then **Settings → System → Developer options**:
  - turn on **USB debugging**
  - turn on **OEM unlocking** (needed for Step 8)

  Plug in the tablet and tap **Allow** on the "Allow USB debugging?" prompt. Until you do, `adb devices` shows the tablet as `unauthorized`.

---

## Step 1 — Identify the device

"Tab 4 10" covers several models that need **different** ROMs:

| Model | Variant |
|---|---|
| **TB-X304L** | 10.1", Snapdragon 425, **LTE** ← this guide |
| TB-X304F | Same, Wi-Fi only |
| TB-X704L / F | "Tab 4 10 **Plus**": different chip, different ROMs |

Flashing a ROM made for the wrong model is the most common way to brick a tablet, so check yours first. The model is printed on the back:

<img src="images/01-back-label.jpg" width="360" alt="Back label of the tablet showing Model: Lenovo TB-X304L (IMEI and serial number blurred)">

And in **Settings → About tablet** (mine is in Greek: model, Android 8.1.0, July 2019 patch, kernel 3.18.71, build `TB-X304L_S001017_190709_ROW`):

| | |
|---|---|
| <img src="images/02-about-tablet-stock.jpg" width="320" alt="About tablet: Lenovo TB-X304L, Android 8.1.0, security patch 5 July 2019"> | <img src="images/03-about-tablet-stock-2.jpg" width="320" alt="About tablet: kernel 3.18.71, build TB-X304L_S001017_190709_ROW, Snapdragon 425"> |

You can also read it all from the PC. These commands only **read** information:

```powershell
adb devices -l
foreach ($k in 'ro.product.model','ro.build.version.release','ro.build.display.id',
               'ro.board.platform','ro.oem_unlock_supported','ro.boot.flash.locked',
               'sys.oem_unlock_allowed','ro.treble.enabled') {
  "$k = $(adb shell getprop $k)"
}
adb shell dumpsys battery | Select-String 'level'
```

What mine reported, and what it means:

| Property | Value | Meaning |
|---|---|---|
| `ro.product.model` | `Lenovo TB-X304L` | The LTE model |
| `ro.board.platform` | `msm8937` | Qualcomm Snapdragon 425 (MSM8917) family |
| `ro.build.display.id` | `TB-X304L_S001017_190709_ROW` | Last official update. ROW = "rest of world" (international) |
| `ro.oem_unlock_supported` | `true` | The bootloader **can** be unlocked |
| `sys.oem_unlock_allowed` | `1` | The OEM unlocking switch is on |
| `ro.boot.flash.locked` | `1` | Currently locked |
| `ro.treble.enabled` | `false` | Not Treble, so generic system images (GSIs) are **not** an option |

---

## Step 2 — Back up the tablet

Unlocking the bootloader wipes **everything**, so copy the internal storage to the PC first.

`adb pull /sdcard/` failed for me halfway through. One app had created a folder literally named `*`, and Windows can't create that. The fix is to copy each top-level folder separately, skipping `Android/data`, which only holds app caches:

```powershell
$dst = "C:\TabletBackup\sdcard"
New-Item -ItemType Directory -Force $dst | Out-Null
adb shell getprop > C:\TabletBackup\getprop.txt          # every device property, for reference
adb shell pm list packages -f > C:\TabletBackup\packages.txt

$items = (adb shell "ls -A /sdcard") -split "`r?`n" | Where-Object { $_ -and $_ -ne 'Android' }
foreach ($i in $items) { adb pull "/sdcard/$i" $dst }
adb pull /sdcard/Android/media "$dst\Android"
```

Then compare the sizes with the tablet (`adb shell "du -sm /sdcard/*"`). Mine came to 170 files, about 1.1 GB, mostly Downloads and Music.

> **Tip:** a large `DCIM/.thumbnails/.thumbdata…` file isn't photos. It's a thumbnail cache.

---

## Step 3 — Choose the ROM (and why it's unofficial)

**There is no official LineageOS for this tablet, and there never was.** LineageOS only publishes builds for devices with a volunteer maintainer who meets their requirements. The official [device list](https://wiki.lineageos.org/devices/) has only two Lenovo devices, both phones.

The best option is an **unofficial LineageOS 17.1 (Android 10)** by **highwaystar_ru** on XDA:
[[ROM][UNOFFICIAL][10.0][tbx304f/l/x] LineageOS 17.1](https://xdaforums.com/t/rom-unofficial-10-0-tbx304f-l-x-lineageos-17-1-for-lenovo-tab4-8-rom-for-the-lenovo-thinkpad-tablet.4259205/)

- **File:** `lineage-17.1-20210408-UNOFFICIAL-TBX304.zip` (April 2021, status "Testing"). Explicitly supports **X304F/L/X**.
- **What "unofficial" means here:** it's normal LineageOS 17.1 source code plus the device-specific parts the official project never had:
  - a [device tree](https://github.com/lenovo-devs/android_device_lenovo_TBX304)
  - an [adapted Lenovo kernel](https://github.com/lenovo-devs/android_kernel_lenovo_msm8953/tree/lineage-17.1-tbx304)
  - Lenovo's [proprietary drivers (vendor blobs)](https://github.com/lenovo-devs/proprietary_vendor_lenovo/tree/lineage-17.1-msm8937)

  The developer's changelog lists fixes for fast charging, OTG and the touchscreen.
- **Trade-offs:**
  - Built and signed by one person, not by LineageOS's servers.
  - **No OTA updates**, and the security patch is frozen at January 2021. That's still 18 months newer than stock.
  - No published checksums.
- **Newer versions?** None for the X304. A developer has posted that they're working on 18.1 (quoted in the thread in August 2026), but nothing has been released. Current LineageOS versions need kernel features that this 3.18-era kernel lacks, which is why there's nothing newer.

**Known issues reported by other X304L owners (from the thread):**

| Issue | Reported fix |
|---|---|
| Stuck on the LineageOS boot animation after coming from stock 8.1. TWRP couldn't mount `/data`. | Properly **Format Data** (not just wipe). People used Pitch Black Recovery, now gone. See Step 10 for how it worked with TWRP. |
| Wi-Fi / Bluetooth not working | Some people flashed LineageOS 16 first, then 17.1. **Mine worked first time.** |

---

## Step 4 — Install the fastboot driver on Windows

In normal Android, Windows talks to the tablet with its built-in ADB driver. In **fastboot mode**, the tablet shows up as `USB\VID_18D1&PID_D00D` with an error (`CM_PROB_FAILED_INSTALL`), and `fastboot devices` lists nothing.

1. Download Google's official **USB driver**: [`usb_driver_r13-windows.zip`](https://dl.google.com/android/repository/usb_driver_r13-windows.zip) (8.3 MB). Extract it.
   I checked the `.cat` files with `Get-AuthenticodeSignature`: signed by **Google LLC**, status Valid.
2. Google's `.inf` doesn't list `PID_D00D`, so **Windows won't pick it automatically**. Install it by hand:
   1. **Device Manager** → *Other devices* → **Android** (yellow ⚠) → right-click → **Update driver**
   2. **Browse my computer for drivers** → **Let me pick from a list…** → *Show All Devices* → **Next**
   3. **Have Disk…** → browse to `usb_driver\android_winusb.inf` → OK
   4. Pick **Android Bootloader Interface** → **Next** → confirm the *Update Driver Warning* with **Yes**
3. Check it:

   ```powershell
   adb reboot bootloader
   fastboot devices                  # now shows the serial + "fastboot"
   fastboot oem device-info          # Device unlocked: false, Device tampered: false
   ```

This is the fastboot screen. The serial number is blurred, and **DEVICE STATE – locked** is the factory state:

<img src="images/04-fastboot-locked.jpg" width="360" alt="Fastboot mode screen: PRODUCT_NAME MSM8917, SECURE BOOT enabled, DEVICE STATE locked">

`fastboot getvar all` is also worth a look. On mine, `system` is 4 GB (plenty of room for LineageOS) and `recovery-hotkey:1` / `fastboot-hotkey:1` mean both modes can be reached with the hardware buttons.

---

## Step 5 — Save a rescue copy of the stock firmware

**This is the most important safety step.** Before touching the bootloader, get Lenovo's official firmware onto the PC. With it, a stuck tablet can always be restored to factory state. Lenovo stopped supporting this tablet in 2019 and could remove the firmware at any time.

1. Install Lenovo's official **Software Fix** tool (formerly *Rescue and Smart Assistant / LMSA*) from [Lenovo Support](https://support.lenovo.com/us/en/downloads/ds101291-rescue-and-smart-assistant-lmsa). I used `software_fix_v7.7.3.15_setup.exe` (150.72 MB, Authenticode signed by **Lenovo**, SHA-256 `184793352AC74C653AE15134CF0D837F51A4EDB2D1E0200D256DB6B30C2BDF93`). It needs a Lenovo account.
2. **Rescue → Tablet**. The "USB connection" option waits for a tablet running Android with debugging on. If your tablet is in fastboot, it gets stuck on the "turn on USB debugging" dialog. Use **Input Serial Number** instead.
3. **Which serial?** Not the one on the fastboot screen, which is the chip's internal ID. Software Fix wants the **Lenovo product serial** (8 characters, e.g. `HA0…`). It's on the box and the back label, and you can read it from the `getprop` dump you saved in Step 2:

   ```powershell
   Select-String -Path C:\TabletBackup\getprop.txt -Pattern 'lenovosn2'
   # [ro.lenovosn2]: [HA0XXXXX]
   ```

4. It found **Lenovo TB-X304L** and offered `TB-X304L_USR_S001018_2210251309_Q21000_ROW_US.zip` (2.1 GB). That's a newer build (S001018, October 2022) than what was on the tablet. Click **Download**.

   <img src="images/05-software-fix-firmware.png" width="600" alt="Software Fix showing Model Name Lenovo TB-X304L and the firmware file TB-X304L_USR_S001018_2210251309_Q21000_ROW_US.zip (2.1 GB), serial blurred">

5. ⚠️ **Stop after the download.** Don't press *Rescue / Start*. That would reflash the stock ROM.
6. The extracted firmware is in `C:\ProgramData\RSA\Download\RomFiles\…` (273 files, 4.3 GB). **Copy it somewhere safe**, because uninstalling Software Fix removes it:

   ```powershell
   robocopy "C:\ProgramData\RSA\Download\RomFiles\TB_X304L_USR_S001018_2210251309_Q21000_ROW_US" `
            "C:\TabletBackup\stock-firmware\TB_X304L_USR_S001018_2210251309_Q21000_ROW_US" /E
   ```

What's inside (so you know it's usable):

- `prog_emmc_firehose_8917_ddr.mbn`: the Qualcomm loader for emergency (EDL / 9008) flashing
- `boot.img`, `recovery.img`, `NON-HLOS.bin` (modem), `sbl1.mbn`, `emmc_appsboot.mbn` (bootloader) and the rest
- `system_N.img` chunks, a plain `rawprogram0.xml.bak`, and encrypted `rawprogram_unsparse_upgrade.x` / `patch0.x`. Software Fix decrypts and uses the encrypted ones itself.

Every file that `rawprogram0.xml.bak` refers to is present, apart from `system.img`, `cache.img` and `userdata.img`. Those ship as numbered chunks.

---

## Step 6 — Download and verify the install files

| File | From | Size | SHA-256 (of my copy) |
|---|---|---|---|
| `lineage-17.1-20210408-UNOFFICIAL-TBX304.zip` | Google Drive link in the [ROM thread](https://xdaforums.com/t/rom-unofficial-10-0-tbx304f-l-x-lineageos-17-1-for-lenovo-tab4-8-rom-for-the-lenovo-thinkpad-tablet.4259205/) | 619 MB | `17cf841b51da90ea0a11b53a133601ca8eb52e8fb36883b27a3531218058418c` |
| `tbx304-twrp-3.4.0-20210407.img` | Google Drive link in the same thread | 25 MB | `eb39059470ae4cf299af8f8603c3a3b4b6cfba370bc6e93735a434d708e1783d` |

> The thread calls the TWRP file `tbx304-twrp-3.4.0-20201207.img`, but the link now serves `…20210407.img`. It's the same developer and the same link, just a newer build.

**Pitch Black Recovery** ([thread](https://xdaforums.com/t/unofficial-recovery-pitchblackrecoveryproject-pbrp-for-lenovo-tab-4-10-tb-x304l-tb-x304f.4451067/)): both MEGA links return *"File cannot be accessed — deleted or disabled by the owner"*. Others in the thread asked for a mirror in September 2026, and the only thing anyone could offer was the TWRP above.

There are no published checksums. The SHA-256 values above are just my copies: matching them shows your download isn't corrupted or swapped since I downloaded it, but it doesn't make an unofficial, single-developer build trustworthy. That part is your call. I checked the files myself:

```powershell
# TWRP: should be an Android boot image
python -c "print(open(r'tbx304-twrp-3.4.0-20210407.img','rb').read(8))"   # b'ANDROID!'
```

```python
# LineageOS zip: CRC-test every entry and read the install script
import zipfile
z = zipfile.ZipFile("lineage-17.1-20210408-UNOFFICIAL-TBX304.zip")
print(z.testzip())   # None = every entry intact
print(z.read("META-INF/com/google/android/updater-script").decode())
```

The install script was reassuring:

- It **aborts on any device that isn't a TB-X304** (`assert(getprop("ro.product.device") == "TB-X304L" || …)`).
- It was built on **exactly** my stock build: `Target: Lenovo/LenovoTB-X304L/X304L:8.1.0/…/S001017_190709_ROW`.
- It only writes the **`system`** and **`boot`** partitions. Bootloader, modem and other low-level partitions are untouched, so there's very little risk of a hard brick.

---

## Step 7 — Remove your Google account

**Settings → Accounts → Google → Remove account.**

Android's *Factory Reset Protection* asks for the last Google account after a wipe. LineageOS without Google apps isn't affected, but **stock** is. If you ever need to restore stock firmware, you won't be locked out. Check from the PC:

```powershell
adb shell dumpsys account | Select-String 'Accounts:'    # Accounts: 0
```

---

## Step 8 — Unlock the bootloader

> ⚠️ **This erases everything on the tablet.** Before running it, check:
>
> - [ ] Backup copied and sizes compared ([Step 2](#step-2--back-up-the-tablet))
> - [ ] Stock firmware copied out of Software Fix's folder ([Step 5](#step-5--save-a-rescue-copy-of-the-stock-firmware))
> - [ ] ROM zip and TWRP downloaded and checked ([Step 6](#step-6--download-and-verify-the-install-files))
> - [ ] Google account removed ([Step 7](#step-7--remove-your-google-account))
> - [ ] Battery above 50%

```powershell
adb reboot bootloader
fastboot flashing unlock
```

The tablet refused the standard command and said exactly what it wanted:

```text
FAILED (remote: 'Need wipe userdata. Do 'fastboot oem unlock-go'')
```

So:

```powershell
fastboot oem unlock-go     # OKAY — unlocks and wipes immediately, no on-screen prompt
```

The tablet wiped itself and booted into the stock setup wizard. It may show an *"Your device has been unlocked and can't be trusted"* warning (*orange state*), which is normal.

<img src="images/06-stock-setup-after-unlock.jpg" width="360" alt="Stock Android 'Hi there' setup screen after the wipe">

The wipe turns USB debugging off. The quickest way back:

1. Skip through setup: language, then skip Wi-Fi and Google.
2. Tap **Build number** 7 times.
3. Turn **USB debugging** on.
4. **Allow** the PC.

Then check the unlock:

```powershell
adb shell getprop ro.boot.verifiedbootstate    # orange   (was: green)
adb shell getprop ro.boot.flash.locked         # 0        (was: 1)
adb reboot bootloader
fastboot oem device-info                       # Device unlocked: true
```

---

## Step 9 — Flash TWRP and boot straight into it

Run these from the folder that holds the downloaded files. If the tablet isn't still in fastboot mode, start with `adb reboot bootloader`.

```powershell
fastboot flash recovery tbx304-twrp-3.4.0-20210407.img   # Sending/Writing 'recovery' OKAY
fastboot boot tbx304-twrp-3.4.0-20210407.img             # Booting OKAY
```

The `fastboot boot` matters. If stock Android starts even once after flashing, it **replaces TWRP with the stock recovery**. Booting the image straight from fastboot avoids both that and the button combos.

TWRP first asks whether to keep `/system` read-only. Either answer is fine, since installing the ROM rewrites `/system` anyway:

| Keep read-only? | TWRP 3.4.0 main menu |
|---|---|
| <img src="images/07-twrp-keep-read-only.jpg" width="320" alt="TWRP Unmodified System Partition: Keep System Read only? screen"> | <img src="images/08-twrp-main-menu.jpg" width="320" alt="TWRP 3.4.0-0 main menu: Install, Wipe, Backup, Restore, Mount, Settings, Advanced, Reboot"> |

TWRP reports the device as `TB-X304X`, one of the names the ROM's install script accepts. It also managed to decrypt stock's `/data`: it showed as `/dev/block/dm-0`.

---

## Step 10 — Format Data

This is the step that left other X304L owners stuck on the boot animation. Stock Android 8.1 **encrypts** `/data`, and the leftover encryption has to go completely. *Wipe* isn't enough; you need **Format Data**.

`adb shell twrp format data` is **not supported** by this TWRP build (`E:Unrecognized script command: 'format'`), so do it on the touchscreen:

1. **Wipe** → **Format Data**, the button on the right. Don't use the *Swipe to Factory Reset* slider.
2. Type **`yes`** → ✓.
3. Wait for **Successful**, then go back to the main menu. **Don't** reboot to system.

| Wipe → Format Data | Data Format Complete |
|---|---|
| <img src="images/09-twrp-wipe-format-data.jpg" width="320" alt="TWRP Wipe screen with Advanced Wipe and Format Data buttons"> | <img src="images/10-twrp-format-complete.jpg" width="320" alt="TWRP Data Format Complete, Successful; log says 'You may need to reboot recovery to be able to use /data again'"> |

Note the last lines of the log: *"You may need to reboot recovery to be able to use /data again."* **Do that.** This is what made the difference:

```powershell
adb reboot recovery          # TWRP stayed installed, so this boots TWRP again
adb shell "mount | grep ' /data '; df -h /data"
# /dev/block/mmcblk0p48 on /data type ext4 ...    <- the raw partition, no more dm-0 (encryption gone)
# 8.7G  20M  8.7G  1% /data
```

Then clear the cache:

```powershell
adb shell "twrp wipe cache; twrp wipe dalvik"
```

---

## Step 11 — Install LineageOS

`adb shell twrp sideload` didn't start sideload mode on this build (the command just hung). Copying the zip onto the freshly formatted storage and installing it from there works just as well:

```powershell
adb push lineage-17.1-20210408-UNOFFICIAL-TBX304.zip /data/media/0/lineage.zip
adb shell sha256sum /data/media/0/lineage.zip      # must match the PC copy
adb shell "twrp install /data/media/0/lineage.zip"
```

```text
Installing zip file '/data/media/0/lineage.zip'
Target: Lenovo/LenovoTB-X304L/X304L:8.1.0/OPM1.171019.026/S001017_190709_ROW:user/release-keys
Patching system image unconditionally...
script succeeded: result was [1.000000]
```

Check what's now on `/system`, then clean up:

```powershell
adb shell "mount /system; grep -E 'ro.lineage.version|ro.build.version.release=|security_patch' /system/system/build.prop; umount /system"
# ro.build.version.release=10
# ro.build.version.security_patch=2021-01-05
# ro.lineage.version=17.1-20210408-UNOFFICIAL-TBX304
adb shell "rm /data/media/0/lineage.zip; twrp wipe cache"
```

(The only "errors" in `/tmp/recovery.log` were TWRP's own MTP and image-loading messages, which are harmless.)

---

## Step 12 — First boot and checks

```powershell
adb reboot
```

The first boot took **about 77 seconds** (allow up to 10 minutes). LineageOS encrypted the fresh `/data` on its own (`ro.crypto.state = encrypted`), which is normal. The point is that it was able to, because the old encryption was gone.

| Setup wizard | Home screen |
|---|---|
| <img src="images/11-lineage-first-boot.jpg" width="320" alt="LineageOS setup wizard welcome screen"> | <img src="images/12-lineage-home-screen.jpg" width="320" alt="LineageOS 17.1 home screen with clock and wallpaper"> |

What I checked:

| Feature | Result |
|---|---|
| Wi-Fi | ✅ Networks listed in the setup wizard, connects |
| Bluetooth | ✅ On (`dumpsys bluetooth_manager`) |
| Camera | ✅ Works |
| GPS | ✅ **GPSTest** (from F-Droid) got a fix |
| Modem | ✅ Detected (`gsm.version.baseband`). Mobile data **not tested**: no SIM |
| Performance | Much faster than stock |

**Testing GPS without Google apps:** install [F-Droid](https://f-droid.org/), then **GPSTest**, and stand outside or right by a window. The **first** fix can take 2–15 minutes, because there's no saved satellite data and no Google assistance. Later fixes take seconds.

---

## Step 13 — After the install

- **Apps without Google:** [F-Droid](https://f-droid.org/) for open-source apps, and Aurora Store for Play Store apps without a Google account. OsmAnd~ (F-Droid) is a good offline map.
- **Mobile data:** if it won't connect with a SIM, add your carrier's APN in *Settings → Network & internet → Mobile network → Access Point Names*.
- **Keep the bootloader unlocked.** Relocking it with a custom ROM installed can make the tablet unbootable.
- **No OTA updates.** This build stays at the January 2021 patch.
- **Keep** the stock firmware copy from Step 5. A USB stick or cloud storage is fine.
- **Cleaning up Software Fix:** uninstalling it asks *"Software Fix has installed drivers… uninstall as well?"*. Answer **Yes**. It had added about 22 Lenovo/Motorola/UNISOC drivers that aren't needed, and it leaves the Google fastboot driver from Step 4 alone. A few leftover folders (`C:\Program Files\Software Fix`, `C:\ProgramData\RSA`) need an administrator PowerShell to delete. `C:\ProgramData\RSA` is where Software Fix keeps downloaded firmware, so delete it only **after** you've copied the firmware out (Step 5).

---

## Going back to stock

1. Reinstall **Software Fix** and copy the saved firmware folder back to `C:\ProgramData\RSA\Download\RomFiles\`.
2. **Rescue → Tablet → Input Serial Number** with the Lenovo serial. If it doesn't pick up the copied folder, it will download the firmware again, as long as Lenovo still offers it.

The firmware's flash map also writes `devinfo` (the partition that stores the lock state), so a full rescue should **relock** the bootloader and leave you at factory state. *I haven't tried this.* Never relock the bootloader by hand (`fastboot oem lock`) while LineageOS is installed.

If the tablet won't even reach fastboot, the firmware contains the EDL loader (`prog_emmc_firehose_8917_ddr.mbn`). One thread member reported recovering an X304F with [`qdl`](https://github.com/linux-msm/qdl) using `emmc` as the storage type. I didn't need this.

---

## Troubleshooting summary

| Problem | Cause | Fix |
|---|---|---|
| `adb devices` shows `unauthorized` | Debugging prompt not accepted | Unlock the screen and tap **Allow** (tick *Always allow*) |
| `adb pull /sdcard/` fails with `Invalid argument` | An app folder named `*`, illegal on Windows | Pull each top-level folder separately and skip `Android/data` |
| `fastboot devices` empty; Device Manager shows *Android* with ⚠ (`VID_18D1&PID_D00D`) | No fastboot driver | Google USB driver → **Have Disk** → *Android Bootloader Interface* |
| Software Fix stuck on "How to turn on USB debugging" | The tablet is in fastboot, so USB detection can't work | Use **Input Serial Number** with `ro.lenovosn2` |
| `fastboot flashing unlock` → `Need wipe userdata. Do 'fastboot oem unlock-go'` | Lenovo's bootloader uses its own command | `fastboot oem unlock-go` |
| After unlocking, adb can't see the tablet | The wipe reset Developer options | Skip setup and re-enable USB debugging |
| Pitch Black Recovery links dead | Removed by its developer | Use TWRP 3.4.0 with Format Data + reboot recovery (Steps 9–10) |
| `twrp format data` → `Unrecognized script command` | Not supported by this TWRP build | Tap **Wipe → Format Data** on the screen |
| `twrp sideload` hangs | Sideload not started by this build | `adb push` the zip to `/data/media/0/` and `twrp install` it |
| Stuck on the LineageOS boot animation (reported by others) | Old stock encryption left on `/data` | Format Data → **reboot recovery** → check `/data` is `mmcblk0p48`, not `dm-0` → reinstall |
| Wi-Fi/BT dead on 17.1 (reported by others) | Unknown | Others: flash LineageOS 16.0 first, then 17.1. Second-hand and not tested here, so read the [16.0 thread](https://xdaforums.com/t/rom-unofficial-9-0-tbx304f-l-x-lineageos-16-0-for-lenovo-tab4-10.4199623/) first |

---

## Credits and links

- **highwaystar_ru**: LineageOS 17.1 for the TB-X304 and the TWRP build. [ROM thread](https://xdaforums.com/t/rom-unofficial-10-0-tbx304f-l-x-lineageos-17-1-for-lenovo-tab4-8-rom-for-the-lenovo-thinkpad-tablet.4259205/) · [LineageOS 16.0 thread](https://xdaforums.com/t/rom-unofficial-9-0-tbx304f-l-x-lineageos-16-0-for-lenovo-tab4-10.4199623/) · [sources](https://github.com/lenovo-devs)
- **Electron.48**: [Pitch Black Recovery for the TB-X304](https://xdaforums.com/t/unofficial-recovery-pitchblackrecoveryproject-pbrp-for-lenovo-tab-4-10-tb-x304l-tb-x304f.4451067/) (downloads no longer available)
- [TWRP and root for Tab 4 8/10 (Plus)](https://xdaforums.com/t/twrp-and-root-for-tab-4-8-10-plus-tb-8704x-f-v-tb-x704l-f-tb-8504x-f-tb-x304l-f.3664407/)
- **LineageOS:** <https://lineageos.org/> · [official device list](https://wiki.lineageos.org/devices/)
- **Lenovo Software Fix:** [download page](https://support.lenovo.com/us/en/downloads/ds101291-rescue-and-smart-assistant-lmsa)
- **Google USB driver:** [developer.android.com](https://developer.android.com/studio/run/win-usb)
- **F-Droid:** <https://f-droid.org/>

Lenovo is a trademark of Lenovo. LineageOS is a trademark of LineageOS LLC. This guide is not affiliated with or endorsed by either.
