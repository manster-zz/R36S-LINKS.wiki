# Table of Contents
- [Black Screen With Backlight](#black-screen-with-backlight)
- [Black Screen Without Backlight](#black-screen-without-backlight)
- [Stuck On This Bootlogo](#stuck-on-this-bootlogo)
- [Stuck During Loading Emulationstation](#stuck-during-loading-emulationstation)
- [White Lines](#white-lines)
- [Small Blinking Line](#small-blinking-line)
- [Themes Keep Disappearing](#themes-keep-disappearing)
- [Stuck in RetroArch](#stuck-in-retroarch)
- [Joystick Problems - Stick Drift](#joystick-problems---stick-drift)
- [Games Not Saving](#games-not-saving)
- [Emulator Settings Keep Resetting](#emulator-settings-keep-resetting)

***

>[!CAUTION]
> ⚠️ The stock microSD cards cause a lot of problems and can get corrupted/defect any time. Change them as soon as possible. Please refer to the [SD Card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards) section and [Compatibility List](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#r3xs-tf2-microsd-card-and-wifi-dongle-compatibility-list).

***

# Black Screen With Backlight
> [!CAUTION]
> There are at least 5 different screen versions for the R36S that often cause problems while setting up the SD card with the Custom Firmware (black screen).

## Cause
Wrong display driver files (.dtb) in the BOOT partition. 

## Solution
You need to use the correct .dtb files. After flashing your desired Custom Firmware to the SD card and **BEFORE** booting up your device, replace the the .dtb files in the BOOT partition with those from your original/stock SD card (see [Backup](https://github.com/manster-zz/R36S-LINKS/wiki/Guides-%E2%80%90-Tutorials-%E2%80%90-How%E2%80%90To's#backup-your-stock-sd-card)).

Tool to identify your screen version: [Which Screen Do I Have?](https://aeolusux.github.io/ArkOS-R3XS/tools/dtbIdentify.htm)

In case you didn't backup you original .dtb files, here's a link (you need to re-flash every time you try a different panel): [R36S-Device Tree Blob](https://github.com/AeolusUX/R36S-DTB)

***
# Black Screen Without Backlight
## Cause

No TF1 (OS) SD card detected (could be a defective card)

## Solution
Insert or change the [SD card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards).

***

# Stuck On This Bootlogo

* That's the bootlogo from the stock SD cards with an outdated firmware. Read the [Guides ‐ Tutorials ‐ How‐To's](https://github.com/manster-zz/R36S-LINKS/wiki/Guides-%E2%80%90-Tutorials-%E2%80%90-How%E2%80%90To's) section carefully.

<table>
  <tr>
    <td><a href='https://github.com/user-attachments/assets/3180a4d5-449a-4f72-8d3a-c1ff0f22b599'><img src="https://github.com/user-attachments/assets/3180a4d5-449a-4f72-8d3a-c1ff0f22b599"  width="300" /></a></td>
    <td><a href='https://new.reddit.com/r/R36S/comments/1dx141n/my_r36s_is_showing_r36s_open_source_console_and/'><img src="https://github.com/user-attachments/assets/0e00b6a6-7127-44fe-a3e7-95c46aaf7008"  width="300" /></a></td>
  </tr>
</table>

***

# Stuck During Loading Emulationstation

* Another SD card problem (corrupted roms/bios or other files). Change the stock card or re-flash your good card.

<table>
  <tr>
    <td><a href='https://www.reddit.com/r/R36S/comments/1d97yta/r36s_booting_problem/'><img src="https://github.com/user-attachments/assets/063e036d-f236-483e-9412-9c6aa6381ad1"  width="300" /></a></td>
    <td><a href='https://www.reddit.com/r/R36S/comments/1d5xowq/stuck_on_boot_screen/'><img src="https://github.com/user-attachments/assets/0929c765-0873-4980-bf68-531b1c1b434e"  width="300" /></a></td>
  </tr>
</table>

***

# White Lines

* Charge the device. It literally says something like "voltage low".

<table>
  <tr>
    <td><a href='https://www.reddit.com/r/R36S/comments/1bhf5wl/help_new_black_screen/'><img src="https://github.com/user-attachments/assets/1754e345-37c4-4972-ad1f-9bda506e8230"  width="300" /></a></td>
    <td><a href='https://www.reddit.com/r/R36S/comments/1d8trxq/new_black_screen_of_death/'><img src="https://github.com/user-attachments/assets/4782f048-8c9a-445a-9254-f59aee3da8a0"  width="300" /></a></td>
    <td><a href='https://www.reddit.com/r/R36S/comments/1aoi2ed/black_screen_with_white_bars_on_boot_device_dead/'><img src="https://github.com/user-attachments/assets/e24a3319-19bf-478e-8265-8c6485667888"  width="300" /></a></td>
    <td><a href='https://github.com/user-attachments/assets/31779df9-00db-4892-a937-0a2f581056c6'><img src="https://github.com/user-attachments/assets/31779df9-00db-4892-a937-0a2f581056c6"  width="300" /></a></td>
  </tr>
</table>

***

# Small Blinking Line

* Blinking Cursor = Looking for TF2 (roms) SD card. Could be a defect card or wrong card settings in the menu.

<table>
  <tr>
    <td><a href='https://github.com/user-attachments/assets/b98f7bbc-af29-473b-8e4b-ba88327bfca1'><img src="https://github.com/user-attachments/assets/b98f7bbc-af29-473b-8e4b-ba88327bfca1"  width="300" /></a></td>
    <td><a href='https://github.com/user-attachments/assets/836d7db1-b901-4e3c-b9e0-a588aa70f761'><img src="https://github.com/user-attachments/assets/836d7db1-b901-4e3c-b9e0-a588aa70f761"  width="300" /></a></td>
  </tr>
</table>

***

# Themes Keep Disappearing

* Another stock [SD card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards) problem which can be solved by using a good card with a fresh OS install.

<table>
  <tr>
    <td><a href='https://www.reddit.com/r/R36S/comments/1cpff43/theme_is_gone_from_r36s/'><img src="https://github.com/user-attachments/assets/4c819b8f-6636-47e9-890f-de92efcd0d15"  width="300" /></a></td>
    <td><a href='https://www.reddit.com/r/R36S/comments/1atoy5g/cant_change_theme/'><img src="https://github.com/user-attachments/assets/60d5f304-864f-46bb-8d66-5b85059968df"  width="300" /></a></td>
  </tr>
</table>

***

# Stuck in RetroArch

* Reboot the device and hold B to enter "Boot and Recovery Tools" (BaRT) and choose "Emulationstation"

<table>
  <tr>
    <td><a href='https://github.com/user-attachments/assets/d0f8227e-3240-4478-be89-0fff76a9e239'><img src="https://github.com/user-attachments/assets/d0f8227e-3240-4478-be89-0fff76a9e239"  width="300" /></a></td>
    <td><a href='https://github.com/user-attachments/assets/2d75c721-4769-4501-bf2d-8bcef52d59f1'><img src="https://github.com/user-attachments/assets/2d75c721-4769-4501-bf2d-8bcef52d59f1"  width="300" /></a></td>
  </tr>
</table>

<table>
  <tr>
    <td><a href='https://github.com/user-attachments/assets/c1dfe30d-a72d-4434-bf0c-4e6f4dd8b02f'><img src="https://github.com/user-attachments/assets/c1dfe30d-a72d-4434-bf0c-4e6f4dd8b02f"  width="300" /></a></td>
    <td><a href='https://github.com/user-attachments/assets/1cf2861a-fbd4-4a35-9b73-bfdceed9f576'><img src="https://github.com/user-attachments/assets/1cf2861a-fbd4-4a35-9b73-bfdceed9f576"  width="300" /></a></td>
  </tr>
</table>

<table>
  <tr>
    <td><a href='https://github.com/user-attachments/assets/d528274f-7df7-4269-afe2-cb7f9f004c74'><img src="https://github.com/user-attachments/assets/d528274f-7df7-4269-afe2-cb7f9f004c74"  width="300" /></a></td>
    <td>Hold B button during boot to enter this menu</td>
  </tr>
</table>

***

# Joystick Problems - Stick Drift

* Common problem in lots of controllers. Can have different causes. Read [this thread](https://www.reddit.com/r/SBCGaming/comments/18dbyxe/r36s_left_analog_defect/) for possible solutions or look for threads with [similar problems](https://www.reddit.com/r/R36S/search/?q=stick+drift&type=link&cId=003fe4f6-ff33-425a-bff3-87c7bcbd1d17&iId=8bf76ce9-7ff7-47cb-ba07-5edf45884330).
* loose connector cable
* defective joystick
* SD card / software related problem

<a href='https://github.com/user-attachments/assets/8b9727dc-568b-4807-aaf7-ff2a8a7d986d'><img src="https://github.com/user-attachments/assets/8b9727dc-568b-4807-aaf7-ff2a8a7d986d"  width="300"/></a>

***

# Games Not Saving

* Bad rom dumps can cause this (stock sd cards) 
* Can also be a user error like not shutting down the device correctly whick causes problems with the auto-save feature

***

# Emulator Settings Keep Resetting

* Don't forget to [save the RetroArch configuration file](https://www.youtube.com/watch?v=NJRAL4DBs9U) after changing things or use [overrides](https://docs.libretro.com/guides/overrides/).

***

>[!CAUTION]
> ⚠️ The stock microSD cards cause a lot of problems and can get corrupted/defect any time. Change them as soon as possible. Please refer to the [SD Card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards) section and [Compatibility List](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#r3xs-tf2-microsd-card-and-wifi-dongle-compatibility-list).