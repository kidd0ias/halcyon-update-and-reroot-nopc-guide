# Halcyon No-PC OTA & Re-Root Guide

A simple, no-PC guide and flashable zip template for updating Halcyon OTA (such as `16.2` → `17.0`) and restoring root (Magisk, KernelSU, or KernelSU Next) directly from your phone using Kernel Flasher and an SD card.

> **WARNING — No PC Safety Net:** Without a PC, you do not have `fastboot` if something goes wrong. This guide was specifically tested on **`tanzanite` (Redmi Note 14 4G, Global A/B)**; other devices, builds, or partition layouts may behave differently. Always verify that your `vendor_boot.img`, OTA `.zip`, and `boot.img` match your exact device and target build, and **back up your important data first**. You proceed at your own risk.

## Table of Contents

- [Requirements](#requirements)
- [Quick Options](#quick-options)
- [Part 1 — Update `vendor_boot` & OTA (A/B Devices)](#part-1--update-vendor_boot--ota-ab-devices)
- [Part 2 — Build a Flashable `boot.img` Zip (On Android)](#part-2--build-a-flashable-bootimg-zip-on-android)
- [Part 3 — Flash the Zip & Verify Root](#part-3--flash-the-zip--verify-root)
- [Note for Non-A/B (A-Only) Devices](#note-for-non-ab-a-only-devices)

## Requirements

- Rooted Android device (Magisk, KernelSU, or KernelSU Next; APatch untested)
- **Kernel Flasher** app installed
- Exact target `vendor_boot.img`
- Exact target Halcyon OTA `.zip` for your device
- Exact target `boot.img` (or an already-patched `boot.img`)
- SD card + file manager (e.g., MT Manager or ZArchiver)

## Quick Options

### Option 1 — Follow This Full Guide
Use the sections below to flash `vendor_boot.img`, install the OTA from your SD card, build the flashable `boot.img` zip, and re-verify root.

### Option 2 — Download the Ready-Made Template Zip
If you do not want to create the folders and script from scratch:

1. Click the green **`<> Code`** button at the top of this repo.
2. Select **Download ZIP**.
3. Extract it and replace `boot.img.placeholder` with your exact patched `boot.img` (renamed to `boot.img`).
4. Delete `docs/` and `README.md` if you want the archive clean, then re-zip `META-INF/` and `boot.img` together at the top level (not the outer folder).
5. Follow [Part 1](#part-1--update-vendor_boot--ota-ab-devices) and [Part 3](#part-3--flash-the-zip--verify-root).

## Part 1 — Update `vendor_boot` & OTA (A/B Devices)

1. **Stage your files on the SD card first**  
   Copy your target OTA `.zip` (and your `boot.img` flashable zip if you already built it) onto your SD card before flashing anything.
2. **Grant root access to Kernel Flasher**  
   Open your root manager and Kernel Flasher, grant Superuser permissions, and force-stop/reopen Kernel Flasher if it still reports no root.
3. **Flash `vendor_boot.img` to both Slot A and Slot B**  
   In Kernel Flasher, flash the new `vendor_boot.img` to both slots so recovery and boot slots stay aligned (equivalent to `fastboot flash vendor_boot --slot=all`).
4. **Decline switching the active slot**  
   When flashing the inactive slot and prompted to switch active slots, tap **No / Cancel** so your current active OS slot stays active.
5. **Reboot straight into Recovery**  
   Skip normal Android boot for now and head directly into Recovery via your power menu or hardware button combo (**Power + Vol Up**).
6. **Install the OTA from SD card**  
   Select **Apply update > Choose from SD card**, pick your target OTA `.zip`, and wait around 2–5 minutes. Skip *Format data* for a dirty update unless a bootloop forces a wipe.
7. **Handle the post-OTA recovery prompt**  
   If your `boot.img` flashable zip is already on the SD card and recovery asks to reboot to recovery for extra zips, tap **Yes** and jump to [Part 3](#part-3--flash-the-zip--verify-root). Otherwise, tap **No** to boot into Android and build the zip in [Part 2](#part-2--build-a-flashable-bootimg-zip-on-android).

## Part 2 — Build a Flashable `boot.img` Zip (On Android)

Grab the repo archive via **Code → Download ZIP** and replace `boot.img.placeholder`, or assemble it manually:

1. **Create the folder layout**  
   Create a workspace folder (for example `Download/ksu_flasher`) and create `META-INF/com/google/android/` inside it.
2. **Place your patched `boot.img` at the root**  
   Put your patched boot image inside `Download/ksu_flasher` and name it exactly `boot.img`.
3. **Write `update-binary`**  
   Inside `META-INF/com/google/android/`, create a file named `update-binary` (no extension) containing:

   ```sh
   #!/sbin/sh

   OUTFD=$2
   ZIPFILE=$3

   ui_print() {
     echo "ui_print $1" > /proc/self/fd/$OUTFD
     echo "ui_print" > /proc/self/fd/$OUTFD
   }

   ui_print "Flashing patched boot.img..."

   SLOT=$(getprop ro.boot.slot_suffix)
   TARGET="/dev/block/by-name/boot$SLOT"

   if [ -n "$SLOT" ]; then
     ui_print "Detected active slot: $SLOT"
   else
     ui_print "No slot suffix detected, assuming A-only device."
   fi

   if [ ! -e "$TARGET" ]; then
     ui_print "Error: $TARGET not found!"
     exit 1
   fi

   unzip -p "$ZIPFILE" boot.img | dd of="$TARGET" bs=4M
   ui_print "Done! Rebooting to system is recommended."
   ```

4. **Compress the files (not the outer folder)**  
   Select `boot.img` and `META-INF` together inside `Download/ksu_flasher`, pack them into a `.zip` (such as `ksu_next_boot.zip`), and copy it to your SD card.

## Part 3 — Flash the Zip & Verify Root

1. **Flash from SD card in Recovery**  
   Go to **Apply update > Choose from SD card** and pick your `ksu_next_boot.zip`.
2. **Confirm past signature verification**  
   If recovery shows a signature verification warning, tap **Yes / Install anyway**.
3. **Reboot & confirm root**  
   Reboot to System, open your root manager (Magisk or KernelSU Next) to confirm root is active, then remove temporary working folders while keeping a backup of your working files.

## Note for Non-A/B (A-Only) Devices

If your device does not use A/B seamless updates (A-only partition scheme), the core process is similar with a few differences:

- **Single Slot Flashing:** In Part 1, you only need to flash `vendor_boot.img` (or `recovery.img`, if your device uses a dedicated recovery partition) once. There is no Slot A/B switching prompt to decline.
- **Target Partition:** The `update-binary` script above automatically handles A-only devices—when `ro.boot.slot_suffix` is empty, it targets `/dev/block/by-name/boot` directly.
- **Backup First:** Because A-only devices do not have an inactive fallback slot, having a working recovery and a backup of your stock `boot.img` on your SD card is especially important.
