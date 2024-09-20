> [!IMPORTANT]
> Wiki moved to [Miraheze](https://handhelds.miraheze.org/wiki/R36S_Handheld_Wiki) due to some problems with GitHub. New content and updates will only be on the new site. Will leave this here as a backup (last changes on August 24, 2024).

# [Link to the new R36S Handheld Wiki](https://handhelds.miraheze.org/wiki/R36S_Handheld_Wiki)

***
<a name="page-top"></a>
# Table of Contents
- [Stock SD Cards](#stock-sd-cards)
- [Black Screen](#black-screen)
- [No rk3326-r35s-linux.dtb on SD card](#no-rk3326-r35s-linuxdtb-on-sd-card)
- [Stuck On The Bootlogo](#stuck-on-the-bootlogo)
- [Stuck During Loading Emulationstation](#stuck-during-loading-emulationstation)
- [White Lines](#white-lines)
- [Small Blinking Line](#small-blinking-line--blinking-cursor)
- [Themes Keep Disappearing](#themes-keep-disappearing)
- [Stuck on Boot](#stuck-on-boot)
- [Stuck in RetroArch](#stuck-in-retroarch)
- [No Gamepads Detected](#no-gamepads-detected)
- [Joystick Problems - Stick Drift](#joystick-problems---stick-drift)
- [Games Not Saving](#games-not-saving)
- [Emulator Settings Keep Resetting](#emulator-settings-keep-resetting)

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Stock SD Cards
>[!CAUTION]
> ⚠️ The stock microSD cards (those that get shipped with the device) cause a lot of problems and can get corrupted/defect any time. They are very cheap quality and unreliable. Change them as soon as possible.

<td><a href='https://github.com/user-attachments/assets/43a44d42-f9ca-4655-b26c-74befaa48f9d'><img src="https://github.com/user-attachments/assets/43a44d42-f9ca-4655-b26c-74befaa48f9d"  width="600"/></a>

<a href='https://github.com/user-attachments/assets/6b395fa1-948c-4997-8e10-81bf565796cf'><img src="https://github.com/user-attachments/assets/6b395fa1-948c-4997-8e10-81bf565796cf"  width="600" /></a>

There have also been [reports](https://www.reddit.com/r/R36S/comments/1crogee/people_here_who_didnt_change_the_original_sd_card/) of these cheap cards overheating and destroying the screen.

## Solution

![samsung](https://github.com/user-attachments/assets/f58674e4-67b2-4107-836b-75faa01fbd2e)
![61nIJnYeOPL _AC_SL1500_](https://github.com/user-attachments/assets/cba51b0a-edf3-4a0a-8ad9-471e0891b55a)
![71jjW9GLOTL _AC_SL1500_](https://github.com/user-attachments/assets/5750b10a-d7cb-4a72-abe8-30afed2259ce)
![71NbDJc7kPL _AC_SL1500_](https://github.com/user-attachments/assets/ce4bd58d-b999-4cc6-ae63-90b319a4773a)
![610RGwnMXCL _AC_SL1000_](https://github.com/user-attachments/assets/7e58bbcf-b3c6-43d1-801b-0ed888dcb763)
![ktc-product-flash-microsd-sdcs2-64gb-sp-1-zm-lg](https://github.com/user-attachments/assets/fa65b935-e37f-410a-8257-daae9e8f1cbf)
![61reR1Z5yAL _AC_SL1430_](https://github.com/user-attachments/assets/78e0b2b1-0398-4b0a-88c1-1885a4a913e7)
![Screenshot 2024-08-08 at 02-15-27 Amazon com PNY 128GB](https://github.com/user-attachments/assets/c3d4a903-e30c-40d9-8413-10d7485bd704)
![Screenshot 2024-08-08 at 02-15-55 Amazon com PNY 64GB P](https://github.com/user-attachments/assets/9d6f0951-c2bc-4142-8ffd-fa3b7275cfb7)
![Screenshot 2024-08-08 at 02-16-30 Amazon com INLAND Mic](https://github.com/user-attachments/assets/cf9d091e-d6a5-43d5-a4d8-d7aa3c35c018)

Use quality/branded microSD cards. Please refer to the [SD Card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards) section and [Compatibility List](https://docs.google.com/spreadsheets/d/1gWxtr-GmwWop-_qGUq022RXxK2aTLpPg9Qra68TQLI8/edit?gid=0#gid=0).

>[!NOTE]
> Not every card will work in the TF2 slot.

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Black Screen
<table>
  <tr>
    <td><a href='https://www.reddit.com/r/SBCGaming/comments/1bz5e80/r36s_black_screen_and_speaker_popping/'><img src="https://github.com/user-attachments/assets/8644fe06-4180-44fc-abd6-69ccc37127b8"  width="300" /></a></td>
    <td><a href='https://www.reddit.com/r/R36S/comments/1ctk89s/broken_device/'><img src="https://github.com/user-attachments/assets/6ef115d2-a4be-4bf4-981f-3e8fbdefa7e0"  width="300" /></a></td>
  </tr>
</table>

## Cause
Wrong "device tree blob" files (.dtb) in the BOOT partition. There are at least 5 different screen versions for the R36S.

## Solution (ArkOS)
You need to use the correct .dtb file. After flashing [ArkOS Community Maintained Image](https://github.com/manster-zz/R36S-LINKS/wiki/Custom-Firmware-%E2%80%90-Operating-System-(OS)#arkos-community-maintained-image) to the SD card and before booting up your device, replace the :page_facing_up:**`rk3326-r35s-linux.dtb`** file in the :file_folder:`BOOT` partition with the one from your original/stock SD card (see [Backup](https://github.com/manster-zz/R36S-LINKS/wiki/Guides-%E2%80%90-Tutorials-%E2%80%90-How%E2%80%90To's#backup-your-stock-sd-card)).

In case you didn't backup you original :page_facing_up:**`rk3326-r35s-linux.dtb`** file, here's a link to all the different versions : [R36S-Device Tree Blob](https://github.com/AeolusUX/R36S-DTB)

## Solution (AmberELEC)
Rename your original :page_facing_up:**`rk3326-r35s-linux.dtb`** to :page_facing_up:**`rk3326-rg351mp-linux.dtb`** and replace this file on the :file_folder:`AMBRELC` partition. If you have no sound, use the .dtb files from this link:[new DTB files for AmberELEC)](https://github.com/tech4bot/r35s/tree/main/new_displays) or use this to fix the sound + the FN button: [Panel 4 (V5) AmberELEC sound + FN button fix](https://github.com/manster-zz/R36S-LINKS/tree/main/Panel%204%20(V5)%20AmberELEC%20sound%20%2B%20FN%20button%20fix)

## Further Troubleshooting
* Try the Panel 4 (V5) version of [ArkOS Community Maintained Image](https://github.com/manster-zz/R36S-LINKS/wiki/Custom-Firmware-%E2%80%90-Operating-System-(OS)#arkos-community-maintained-image)
* Make sure you are using the correct dtb file with the correct name
* Re-flash every time you try a different .dtb
* Replace the .dtb file before booting up the first time
* Delete the .dtb file first instead of replacing it
* Use a different tool for flashing (Rufus, Win32DiskImager, ApplePi-Baker). balenaEtcher is not recommended
* Flash the firmware image on a different PC

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# No rk3326-r35s-linux.dtb on SD card
<a href='https://github.com/user-attachments/assets/5c1a6a01-68eb-4ee4-bc40-c309a79d56be'><img src="https://github.com/user-attachments/assets/5c1a6a01-68eb-4ee4-bc40-c309a79d56be"  width="300"/></a>

If your stock SD card dtb file is :page_facing_up:**`rk3326-evb-lp3-v12-linux.dtb`**, you got the [EmuELEC clone](https://github.com/manster-zz/R36S-LINKS/wiki/The-R36S#emuelec-clone) that is not compatible with ArkOS/AmberELEC.

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Stuck On The Bootlogo
<table>
  <tr>
    <td><a href='https://github.com/user-attachments/assets/3180a4d5-449a-4f72-8d3a-c1ff0f22b599'><img src="https://github.com/user-attachments/assets/3180a4d5-449a-4f72-8d3a-c1ff0f22b599"  width="300" /></a></td>
    <td><a href='https://new.reddit.com/r/R36S/comments/1dx141n/my_r36s_is_showing_r36s_open_source_console_and/'><img src="https://github.com/user-attachments/assets/0e00b6a6-7127-44fe-a3e7-95c46aaf7008"  width="300" /></a></td>
  </tr>
</table>

## Cause
SD card problem. That's the bootlogo from the stock SD cards with an outdated firmware.

## Solution
Change the [SD Card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards).

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Stuck During Loading Emulationstation
<table>
  <tr>
    <td><a href='https://www.reddit.com/r/R36S/comments/1d97yta/r36s_booting_problem/'><img src="https://github.com/user-attachments/assets/063e036d-f236-483e-9412-9c6aa6381ad1"  width="300" /></a></td>
    <td><a href='https://www.reddit.com/r/R36S/comments/1d5xowq/stuck_on_boot_screen/'><img src="https://github.com/user-attachments/assets/0929c765-0873-4980-bf68-531b1c1b434e"  width="300" /></a></td>
  </tr>
</table>

## Cause
SD card problem (corrupted roms/bios or other files)

## Solution
Change the [SD Card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards) or re-flash your good card.

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# White Lines
<table>
  <tr>
    <td><a href='https://www.reddit.com/r/R36S/comments/1bhf5wl/help_new_black_screen/'><img src="https://github.com/user-attachments/assets/1754e345-37c4-4972-ad1f-9bda506e8230"  width="300" /></a></td>
    <td><a href='https://www.reddit.com/r/R36S/comments/1d8trxq/new_black_screen_of_death/'><img src="https://github.com/user-attachments/assets/4782f048-8c9a-445a-9254-f59aee3da8a0"  width="300" /></a></td>
    <td><a href='https://www.reddit.com/r/R36S/comments/1aoi2ed/black_screen_with_white_bars_on_boot_device_dead/'><img src="https://github.com/user-attachments/assets/e24a3319-19bf-478e-8265-8c6485667888"  width="300" /></a></td>
    <td><a href='https://github.com/user-attachments/assets/31779df9-00db-4892-a937-0a2f581056c6'><img src="https://github.com/user-attachments/assets/31779df9-00db-4892-a937-0a2f581056c6"  width="300" /></a></td>
  </tr>
</table>

## Cause
Battery is empty. It says something like "Voltage level" if you look closely.

## Solution
Charge the device with a 5V 1.5A-2A adapter and a USB-A to USB-C cable. Charging via Computer/Laptop USB ports also works fine.

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Small Blinking Line / Blinking Cursor
<table>
  <tr>
    <td><a href='https://github.com/user-attachments/assets/b98f7bbc-af29-473b-8e4b-ba88327bfca1'><img src="https://github.com/user-attachments/assets/b98f7bbc-af29-473b-8e4b-ba88327bfca1"  width="300" /></a></td>
    <td><a href='https://github.com/user-attachments/assets/836d7db1-b901-4e3c-b9e0-a588aa70f761'><img src="https://github.com/user-attachments/assets/836d7db1-b901-4e3c-b9e0-a588aa70f761"  width="300" /></a></td>
  </tr>
</table>

## Cause
Blinking Cursor = Looking for TF2 (roms) SD card

Can happen after upgrading

Wrong card setting in the menu

## Solution
Re-flash the TF1 OS [SD Card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards), or change the rom card slot via a script. Read the comments in [this thread](https://www.reddit.com/r/R36S/comments/1bz2l05/blinking_cursor_top_left_after_flashing_new_sd/) for a possible solution.

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Themes Keep Disappearing
<table>
  <tr>
    <td><a href='https://www.reddit.com/r/R36S/comments/1cpff43/theme_is_gone_from_r36s/'><img src="https://github.com/user-attachments/assets/4c819b8f-6636-47e9-890f-de92efcd0d15"  width="300" /></a></td>
    <td><a href='https://www.reddit.com/r/R36S/comments/1atoy5g/cant_change_theme/'><img src="https://github.com/user-attachments/assets/60d5f304-864f-46bb-8d66-5b85059968df"  width="300" /></a></td>
  </tr>
</table>

## Cause
SD card problem - SD card is slowly corrupting/dying

## Solution
Change the [SD Card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards)

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Stuck on Boot
<a href='https://www.reddit.com/r/SBCGaming/comments/17a6bws/rk3326_handheld_troubleshoot/'><img src="https://github.com/user-attachments/assets/9a31b394-cca8-4d66-9ed3-6d2c929f5e24"  width="300" /></a>

## Cause
Another SD card problem

## Solution
Change the [SD Card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards)

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Stuck in RetroArch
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

## Cause
Accidentally enabled the option to use RetroArch as the main frontend.

## Solution
Reboot the device and hold B to enter "Boot and Recovery Tools" (BaRT) and choose "Emulationstation".

<table>
  <tr>
    <td><a href='https://github.com/user-attachments/assets/d528274f-7df7-4269-afe2-cb7f9f004c74'><img src="https://github.com/user-attachments/assets/d528274f-7df7-4269-afe2-cb7f9f004c74"  width="300" /></a></td>
    <td>Hold B button during boot to enter this menu (ArkOS)</td>
  </tr>
</table>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# No Gamepads Detected
<a href='https://www.reddit.com/r/R36S/comments/1cmg10p/no_gamepads_detected/'><img src="https://github.com/user-attachments/assets/a729ebfa-4e15-40e0-a822-55b7bbe93783"  width="300"/></a>

## Cause
Wrong .dtb files

Or a SD card problem

## Solution
Use the correct .dtb files or change the [SD Card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards)

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Joystick Problems - Stick Drift

## Cause
Common problem in lots of controllers. Can have different causes. 

loose connector cable

defective joystick

SD card / software related problem

## Solution
Read [this thread](https://www.reddit.com/r/SBCGaming/comments/18dbyxe/r36s_left_analog_defect/) for possible solutions or look for threads with [similar problems](https://www.reddit.com/r/R36S/search/?q=stick+drift&type=link&cId=003fe4f6-ff33-425a-bff3-87c7bcbd1d17&iId=8bf76ce9-7ff7-47cb-ba07-5edf45884330).

<a href='https://github.com/user-attachments/assets/8b9727dc-568b-4807-aaf7-ff2a8a7d986d'><img src="https://github.com/user-attachments/assets/8b9727dc-568b-4807-aaf7-ff2a8a7d986d"  width="300"/></a>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Games Not Saving
Bad rom dumps can cause this (stock sd cards).

Can also be a user error like not shutting down the device correctly which causes problems with the auto-save feature.

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Emulator Settings Keep Resetting
Don't forget to [save the RetroArch configuration file](https://www.youtube.com/watch?v=NJRAL4DBs9U) after changing things or use [overrides](https://docs.libretro.com/guides/overrides/).

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

>[!CAUTION]
> ⚠️ The stock microSD cards cause a lot of problems and can get corrupted/defect any time. Change them as soon as possible. Please refer to the [SD Card](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards) section and [Compatibility List](https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#r3xs-tf2-microsd-card-and-wifi-dongle-compatibility-list).

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

|:arrow_left: Previous Page: [Hardware Modifications](https://github.com/manster-zz/R36S-LINKS/wiki/Hardware-Modifications)       |              ⬆️ <a href="#page-top">Back to top</a>              |:arrow_right: Next Page: [Misc Links and Other Handhelds](https://github.com/manster-zz/R36S-LINKS/wiki/Misc-Links-and-Other-Handhelds)
|---------------------------|---------------------------|---------------------------|
