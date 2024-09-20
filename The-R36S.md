> [!IMPORTANT]
> Wiki moved to [Miraheze](https://handhelds.miraheze.org/wiki/R36S_Handheld_Wiki) due to some problems with GitHub. New content and updates will only be on the new site. Will leave this here as a backup (last changes on August 24, 2024).

# [Link to the new R36S Handheld Wiki](https://handhelds.miraheze.org/wiki/R36S_Handheld_Wiki)

***
<a name="page-top"></a>
# Table of Contents
- [Overview](#overview)
- [Specification](#specification)
- [Reviews](#reviews)
- [Different Display Panels / Screen Versions](#different-display-panels--screen-versions)
- [Different Colors](#different-colors)
- [Different Boxes and Labels](#different-packaging---boxes---labels---sellers)
- [Clone of a Clone of a Clone?](#clone-of-a-clone-of-a-clone)
- [R36S Clone / Revision](#r36s-clone--revision)
- [EmuELEC Clone](#emuelec-clone)
- [R33S](#r33s)
- [R35S](#r35s)
- [More Clones or Similar Devices](#more-clones-or-similar-devices)

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Overview

### High Resolution 3D Render
<table>
  <tr>
    <td><a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/16d575d5-04b0-4323-8040-e859ca3455ee'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/97be141f-64f4-4c6a-ae75-660071f131c4"  height="300" /></a></td>
    <td><a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/8e89e74b-0feb-4fa3-b044-39cc83b5eb37'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/4f03e5a5-b2a5-4742-9824-909981e3813f"  height="300" /></a></td>

  </tr>
</table>


### User Manual

> [!NOTE]
> "Key Function/Combinations" list is outdated. Please refer to the official [HotKeys](https://github.com/manster-zz/R36S-LINKS/wiki/Hotkeys) list of the available [Custom Firmwares](https://github.com/manster-zz/R36S-LINKS/wiki/Custom-Firmware-%E2%80%90-Operating-System-(OS)).

[<img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/26feb2a3-7598-4223-94b0-6aebcd0cce7b"  width="600" />](https://github.com/manster-zz/R36S-LINKS/assets/876960/26feb2a3-7598-4223-94b0-6aebcd0cce7b)

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Specification

Brand: GAME CONSOLE | GAME STATION | POCKET BOY

:date:Release date: 10 / 2023

:moneybag:Price: ~$40 (on aliexpress sale sometimes only around $25)

| Specification      <br> | Detail                |
| ----------------------- | --------------------- |
| SoC<br>                 | Rockchip RK3326       |
| CPU<br>                 | Cortex-A35        |
| CPU Cores                 | 4 Cores       |
| CPU Threads                | 4 Threads       |
| GPU Clock Speed                 | 1.3-1.5 GHz             |
| Architecture                | ARM       |
| GPU<br>                 | Mali-G31 MP2             |
| GPU Clock Speed                 | 520 MHz            |
| RAM<br>                 | 1GB DDR3L             |
| Screen<br>              | 3.5"                  |
| Aspect Ratio            | 4:3                   |
| Screen Type             | IPS                   |
| Speaker                 | Mono 8W speaker       |
| OS                      | Linux                 |
| Storage                 | 2x microSD card slots |
| Battery                 | 3000/3200mAh <sup>1</sup>             |
| Dimensions              | 13cm × 8.3cm × 3.5cm    |
| Weight                  | 187 g <sup>2</sup>             |


> <sup>1</sup> :battery:Some sellers state that the battery is 3500mAh, but that's not true. Usually it's a removable 3.7 V 3000 or 3200 mAh Li-ion battery (type 804066) with a standard 2-pin JST 1.25mm connector - [Battery Replacement Guide](https://techtactician.com/r36s-handheld-battery-replacement/)

> <sup>2</sup> needs confirmation

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Reviews

<details>
<summary>CLICK HERE TO EXPAND</summary>

> ### I Can't Believe This is Only $40 -- R36S Review (by Retro Game Corps)
> https://www.youtube.com/watch?v=1JazW_Rf0Ko

> <a href="http://www.youtube.com/watch?feature=player_embedded&v=1JazW_Rf0Ko
> " target="_blank"><img src="http://img.youtube.com/vi/1JazW_Rf0Ko/0.jpg" 
> alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

> ### The New R36S is a FUNTASTIC Value for $47 (Review) (by Retro Handhelds)
> https://www.youtube.com/watch?v=w41YLvNqZE4

> <a href="http://www.youtube.com/watch?feature=player_embedded&v=w41YLvNqZE4
> " target="_blank"><img src="http://img.youtube.com/vi/w41YLvNqZE4/0.jpg" 
> alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

> ### The R36S 8 Months Later: Still The King of Ultra-Budget Retro Handhelds? (by GravelWare)
> https://www.youtube.com/watch?v=l9a2mEFkB4s

> <a href="http://www.youtube.com/watch?feature=player_embedded&v=l9a2mEFkB4s
> " target="_blank"><img src="http://img.youtube.com/vi/l9a2mEFkB4s/0.jpg" 
> alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>
</details>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Different Display Panels / Screen Versions

> [!CAUTION]
> There are at least 5 different screen versions for the R36S that often cause problems while setting up the SD card with the Custom Firmware ([black screen](https://github.com/manster-zz/R36S-LINKS/wiki/Problems-and-Troubleshooting#black-screen)).

You need to use the correct .dtb file. After flashing [ArkOS Community Maintained Image](https://github.com/manster-zz/R36S-LINKS/wiki/Custom-Firmware-%E2%80%90-Operating-System-(OS)#arkos-community-maintained-image) to the SD card and before booting up your device, replace the :page_facing_up:**`rk3326-r35s-linux.dtb`** file in the :file_folder:`BOOT` partition with the one from your original/stock SD card (see [Backup](https://github.com/manster-zz/R36S-LINKS/wiki/Guides-%E2%80%90-Tutorials-%E2%80%90-How%E2%80%90To's#backup-your-stock-sd-card)).

In case you didn't backup you original :page_facing_up:**`rk3326-r35s-linux.dtb`** file, here's a link to all the different versions : [R36S-Device Tree Blob](https://github.com/AeolusUX/R36S-DTB)

#### AmberELEC
Rename your original :page_facing_up:**`rk3326-r35s-linux.dtb`** to :page_facing_up:**`rk3326-rg351mp-linux.dtb`** and replace this file on the :file_folder:`AMBRELC` partition.

## Further Troubleshooting
* Try the Panel 4 (V5) version of [ArkOS Community Maintained Image](https://github.com/manster-zz/R36S-LINKS/wiki/Custom-Firmware-%E2%80%90-Operating-System-(OS)#arkos-community-maintained-image)
* Make sure you are using the correct dtb file with the correct name
* Re-flash every time you try a different .dtb
* Replace the .dtb file before booting up the first time
* Delete the .dtb file first instead of replacing it
* Use a different tool for flashing (Rufus, Win32DiskImager, ApplePi-Baker). balenaEtcher is not recommended
* Flash the firmware image on a different PC

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

## Tool to identify your screen version (backed up .dtb file needed)
[Which Screen Do I Have?](https://aeolusux.github.io/ArkOS-R3XS/tools/dtbIdentify.htm)

> "device tree blob" - They indicate to the actual driver the location and type of the display hardware (and everything else in the system), because there's no automatic discovery on ARM platforms ([source](https://www.reddit.com/r/SBCGaming/comments/1e9o5nc/comment/lemam7s/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button))

## V1 Original Screen vs V5 Panel 4
Click on the images to get to the comparison test

<a href='https://github.com/manster-zz/R36S-LINKS/wiki/V1-Original-Screen-vs-V5-Panel-4-Comparison'><img src="https://github.com/user-attachments/assets/21b141fd-84bb-47b6-848b-aad7be1041aa"  width="300"/></a>

<a href='https://github.com/manster-zz/R36S-LINKS/wiki/V1-Original-Screen-vs-V5-Panel-4-Comparison'><img src="https://github.com/user-attachments/assets/a245952d-5299-4857-9c48-ffc62f621b2f"  width="300"/></a>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Different Colors

<a href='https://www.youtube.com/watch?v=EqNoimuq59k'><img src="https://github.com/user-attachments/assets/1d3eec53-a187-4cb6-8764-ac678b0184f4"  width="700"/></a>

| Color     | Preview       | Hands-on ![](https://img.shields.io/badge/YouTube-FF0000?style=flat&logo=youtube&logoColor=white)    |Notes|
| ---------------|:-------------:|:-------------:|:-------------:|
| White          |[<img src="https://i.imgur.com/Ys6cSrr.png" width="300">](https://i.imgur.com/Ys6cSrr.png)| <a href='https://www.youtube.com/watch?v=luxsS46vFNo'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/4cdc2824-f279-4a07-9b1d-581d9c2bbc3a"  width="300"/></a>||
| Transparent Black        |[<img src="https://i.imgur.com/keEK2d0.png" width="300">](https://i.imgur.com/keEK2d0.png)| <a href='https://www.youtube.com/watch?v=1JazW_Rf0Ko'><img src="https://img.youtube.com/vi/1JazW_Rf0Ko/0.jpg"  width="300"/></a>||
| Transparent purple          |[<img src="https://i.imgur.com/aJabw1E.png" width="300">](https://i.imgur.com/aJabw1E.png)|<a href='https://www.youtube.com/watch?v=w41YLvNqZE4'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/8fdedb04-3a09-47eb-9a57-a9f0aa86434c"  width="300"/></a>||
| Red         |[<img src="https://i.imgur.com/SUPAZ2R.png" width="300">](https://i.imgur.com/SUPAZ2R.png)| <a href='https://www.youtube.com/watch?v=FSGDuLth3zA'><img src="https://img.youtube.com/vi/FSGDuLth3zA/0.jpg"  width="300"/></a>||
| Transparent Orange         |[<img src="https://i.imgur.com/kINxaER.jpg" width="300">](https://i.imgur.com/kINxaER.jpg)| <a href='https://www.youtube.com/watch?v=KeejLyGSDPA'><img src="https://img.youtube.com/vi/KeejLyGSDPA/0.jpg"  width="300"/></a>||
| Transparent Blue #1|[<img src="https://i.imgur.com/njjeUX9.png" width="300">](https://i.imgur.com/njjeUX9.png)| <a href='https://www.youtube.com/watch?v=cNYIv3X34_Q'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/34d2cff3-664b-4bb4-bae8-7bb54850daad"  width="300"/></a>| only sold at GameCove and LTAB Gaming Hub|
| Light Grey | <a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/c2391214-902b-41c6-a32e-cbfd3aa85808'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/c2391214-902b-41c6-a32e-cbfd3aa85808"  width="300"/></a> | <a href='https://www.youtube.com/watch?v=mtTWOCOkWW0'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/1bcd63f3-d1af-487e-a648-c281cb671b81"  width="300"/></a>|discontinued|
| Transparent Blue #2| <a href='https://github.com/user-attachments/assets/9acc159f-f81b-425b-a146-56fe9371dbb8'><img src="https://github.com/user-attachments/assets/9acc159f-f81b-425b-a146-56fe9371dbb8"  width="300"/></a> |<a href='https://www.youtube.com/watch?v=lMY90s1x6V8'><img src="https://github.com/user-attachments/assets/6e3bced2-a6c7-4b54-a52e-b0ad2b35b65d"  width="300"/></a> |first seen in middle of July 2024|
| Transparent Green| <a href='https://github.com/user-attachments/assets/05384828-f048-49c9-8d4f-d969c28633e1'><img src="https://github.com/user-attachments/assets/05384828-f048-49c9-8d4f-d969c28633e1"  width="300"/></a> |<a href='https://www.youtube.com/watch?v=1Na6xYELW1Y'><img src="https://github.com/user-attachments/assets/bc2dbd6a-6608-48a8-835a-b870890a072e"  width="300"/></a> |first seen in middle of July 2024|
|Transparent Red|<a href='https://github.com/user-attachments/assets/bad59b64-e3ec-4908-8d75-c22d156f46ba'><img src="https://github.com/user-attachments/assets/bad59b64-e3ec-4908-8d75-c22d156f46ba"  width="300"/></a>|<a href='https://www.youtube.com/watch?v=EqNoimuq59k'><img src="https://github.com/user-attachments/assets/06ad98f1-705a-47d7-8c2f-3c69c8a44cf8"  width="300"/></a>|first seen at the end of July 2024|
| ? | <a href='https://github.com/manster-zz/R36S-LINKS/wiki/Unreleased-color'><img src="https://github.com/user-attachments/assets/0885a015-8a4e-467f-8571-e732fdbda639"  width="300"/></a> | |[unreleased color](https://github.com/manster-zz/R36S-LINKS/wiki/Unreleased-color)|

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Different Packaging - Boxes - Labels - Sellers

> [!NOTE]
> The R36S has different manufacturers across china. Some devices get shipped without screen protector, quality control sticker and the back sticker. Earlier models even had a typo on the back label, Consoie instead of Console.

Thanks to [AeolusUX (u/norucus)](https://www.reddit.com/user/norucus/) for helping me in this section.

***

### Contents In The Box

> This varies from manufacturer to manufacturer.

[<img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/e81e2117-a713-4b7c-b9fe-1afc64d591d9"  width="200" />](https://github.com/manster-zz/R36S-LINKS/assets/876960/e81e2117-a713-4b7c-b9fe-1afc64d591d9)

***

### Typo on the back label

[<img src="https://i.imgur.com/oL88LHt.png" width="200">](https://i.imgur.com/oL88LHt.png)

***

| Box    | Preview       | Back Label     | Notes       |
| ---------------|:-------------------:| ---------------|:-------------:|
| GAME MASTER          |<a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/569c72f7-8593-436c-978b-b26be10ba7ed'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/569c72f7-8593-436c-978b-b26be10ba7ed"  width="250" /></a>|[<img src="https://i.imgur.com/sZ4cluU.png" width="250">](https://i.imgur.com/sZ4cluU.png)| These often get shipped without the stickers and screen protector.          |
| GAME CONSOLE ("WOW") #1          |[<img src="https://i.imgur.com/Zi5oLPw.jpeg](https://i.imgur.com/Zi5oLPw.jpeg)" height="250">](https://i.imgur.com/Zi5oLPw.jpeg)|[<img src="https://i.imgur.com/5SVUFRQ.png" width="250">](https://i.imgur.com/5SVUFRQ.png) | |
| GAME CONSOLE ("WOW") #2          |[<img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/02f381e3-464f-44fc-9601-c55ec65188df](https://github.com/manster-zz/R36S-LINKS/assets/876960/02f381e3-464f-44fc-9601-c55ec65188df)" height="250">](https://github.com/manster-zz/R36S-LINKS/assets/876960/02f381e3-464f-44fc-9601-c55ec65188df)|[<img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/8ea94083-6593-43c4-8d3f-60558e33e62d](https://github.com/manster-zz/R36S-LINKS/assets/876960/8ea94083-6593-43c4-8d3f-60558e33e62d)" width="250">](https://github.com/manster-zz/R36S-LINKS/assets/876960/8ea94083-6593-43c4-8d3f-60558e33e62d) | |
| GAME CONSOLE ("WOW") #3          |[<img src="https://i.imgur.com/vsV2s7n.jpeg](https://i.imgur.com/vsV2s7n.jpeg)" height="250">](https://i.imgur.com/vsV2s7n.jpeg)| | |
| GAME CONSOLE #1          |[<img src="https://i.imgur.com/HzbYAbS.jpeg" height="250">](https://i.imgur.com/HzbYAbS.jpeg)| | |
| GAME CONSOLE #2          |[<img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/0d2bf9f4-b21e-417d-aa4c-4dc388c33d1c" height="250">](https://github.com/manster-zz/R36S-LINKS/assets/876960/0d2bf9f4-b21e-417d-aa4c-4dc388c33d1c) [<img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/7a00a9d2-ad2e-4116-919a-343c81ec5372" height="250">](https://github.com/manster-zz/R36S-LINKS/assets/876960/7a00a9d2-ad2e-4116-919a-343c81ec5372) | [<img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/cf1e5402-85c1-4364-9739-d463c1ab5435" width="250">](https://github.com/manster-zz/R36S-LINKS/assets/876960/cf1e5402-85c1-4364-9739-d463c1ab5435)|One of my devices. Ordered on June 21, 2024 from Global Factory Selection Store on Aliexpress - [Display Panel 4](https://github.com/manster-zz/R36S-LINKS/wiki/The-R36S#different-display-panels--screen-versions) |
| GAME CONSOLE #3          |[<img src="https://i.imgur.com/gZQnLw2.jpeg" height="250">](https://i.imgur.com/gZQnLw2.jpeg)| | |
| GAME CONSOLE #4          |[<img src="https://i.imgur.com/3Tus8DC.jpeg" height="250">](https://i.imgur.com/3Tus8DC.jpeg)| | |
| HANDHELD GAMECONSOLE          |[<img src="https://i.imgur.com/qt0JU89.jpeg" height="250">](https://i.imgur.com/qt0JU89.jpeg)|[<img src="https://i.imgur.com/FTgFz3J.png" width="250">](https://i.imgur.com/FTgFz3J.png)| |
| POCKET BOY          |[<img src="https://i.imgur.com/dIYiL8X.jpeg" height="250">](https://i.imgur.com/dIYiL8X.jpeg)|[<img src="https://i.imgur.com/qIkqTUD.jpeg" width="250">](https://i.imgur.com/qIkqTUD.jpeg)| Packaging from GameCove |
| LTAB / LTB01 GAMING CONSOLE          |[<img src="https://i.imgur.com/16Nqoas.jpeg" height="250">](https://i.imgur.com/16Nqoas.jpeg) [<img src="https://github.com/user-attachments/assets/b82f1567-6a96-4335-b3fa-7245f9095785" height="250">](https://github.com/user-attachments/assets/b82f1567-6a96-4335-b3fa-7245f9095785)|[<img src="https://github.com/user-attachments/assets/d37ff1cb-6e63-465e-85c6-83903e1c242f" width="250">](https://github.com/user-attachments/assets/d37ff1cb-6e63-465e-85c6-83903e1c242f)|Packaging from LTAB Gaming Hub|
| GAME CONSOLE ("GO")         |[<img src="https://i.imgur.com/YQQqPRY.jpeg" width="250" >](https://i.imgur.com/YQQqPRY.jpeg)|[<img src="https://i.imgur.com/RF4y2MA.png" width="250">](https://i.imgur.com/RF4y2MA.png) | Some of the R36S [Clones](https://github.com/manster-zz/R36S-LINKS/wiki/The-R36S#r36s-clone--revision) get shipped in these according to reddit and aliexpress reviews. (07/2024)|

If you have a new one, or one of the missing back labels, please [share them here](https://www.reddit.com/r/R36S/comments/1dssln7/every_different_r36s_box_and_label_i_could_find/).

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# Clone of a Clone of a Clone?

The R36S is the successor of the R35S, which is a clone of the Powkiddy RGB20S, which is basically a clone of the ANBERNIC RG351MP.

[<img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/8ef2e12a-1998-4d71-bb6c-9da656fe25b6"  width="600" />](https://github.com/manster-zz/R36S-LINKS/assets/876960/8ef2e12a-1998-4d71-bb6c-9da656fe25b6)

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# R36S Clone / Revision

[<img src="https://i.imgur.com/YQQqPRY.jpg"  width="300" />](https://i.imgur.com/YQQqPRY.jpg)

In June of 2024, vendor(s) on aliexpress were sending out new R36S clones (backlabel is R35S+ or R36S+) with a few differences to the original R36S. There are discussions on reddit [here](https://www.reddit.com/r/R36S/comments/1dpxh14/new_r36s_update_the_r36s_modelsare_a_major/), [here](https://www.reddit.com/r/R36S/comments/1dex50s/new_frost_r36s/) and [here](https://www.reddit.com/r/R36S/comments/1duca26/those_new_r36s_clones_have_a_green_led/) about these newer devices. Known changes are:

* The holes around the joysticks are smaller
* Labels on the buttons are thinner
* Different joysticks
* Original screen version
* The buttons feel different
* Some have a green LED light instead of blue

It's unclear where/how those clones are sold. If you look at "Data Frog R36S" listings on aliexpress, and check the review pics, you can spot a few of these clones there. Clones are also found in the reviews from 3C MOKER Store (July 2024).

<table>
  <tr>
    <td><a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/1661a96d-3235-4d27-8740-8073a3128bc4'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/1661a96d-3235-4d27-8740-8073a3128bc4"  width="400" /></a></td>
    <td><a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/a732b961-78ea-4bfa-a526-423a53c38db5'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/a732b961-78ea-4bfa-a526-423a53c38db5"  width="400" /></a></td>
  </tr>
</table>
<table>
  <tr>
    <td><a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/34f326b0-62f7-4d41-979d-91fe77f07155'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/34f326b0-62f7-4d41-979d-91fe77f07155"  width="400" /></a></td>
    <td><a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/57b28838-6227-4182-a525-58ebc0c3e5af'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/57b28838-6227-4182-a525-58ebc0c3e5af"  width="400" /></a></td>
  </tr>
</table>

<a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/dbda7b49-90be-4b74-9c1c-3c113b3e8c9d'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/dbda7b49-90be-4b74-9c1c-3c113b3e8c9d"  width="150" /></a>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# EmuELEC Clone

First spotted: 08 / 2024

Known differences:

* Onboard storage for the OS
* Uses the same firmware as the <a href='https://github.com/user-attachments/assets/eddc3734-34a5-4d98-b613-85b107906edd'>Gaminja/Kinhank K36</a> (EmuELEC ES V4.7)
* ArkOS/AmberELEC not working (as of August 24, 2024)
* Charging animation when the device is turned off

<table>
  <tr>
    <td><a href='https://github.com/user-attachments/assets/557be962-d274-460d-a0c3-61d94030cdaf'><img src="https://github.com/user-attachments/assets/557be962-d274-460d-a0c3-61d94030cdaf"  width="300" /></a></td>
    <td><a href='https://github.com/user-attachments/assets/fc4c192c-8b88-4177-bc73-3efccc93b9b5'><img src="https://github.com/user-attachments/assets/fc4c192c-8b88-4177-bc73-3efccc93b9b5"  width="300" /></a></td>
    <td><a href='https://github.com/user-attachments/assets/6fdae953-8e94-4dea-b551-066abf5e4eac'><img src="https://github.com/user-attachments/assets/6fdae953-8e94-4dea-b551-066abf5e4eac"  width="300" /></a></td>
  </tr>
</table>

<td><a href='https://github.com/user-attachments/assets/d9f2d04a-efd2-4383-86c8-01540c0c95de'><img src="https://github.com/user-attachments/assets/d9f2d04a-efd2-4383-86c8-01540c0c95de"  width="300" /></a></td>
<a href='https://github.com/user-attachments/assets/ef0355ba-66f1-4f6b-813f-db860bd378ea'><img src="https://github.com/user-attachments/assets/ef0355ba-66f1-4f6b-813f-db860bd378ea"  width="300" /></a>


Sources:
* https://www.reddit.com/r/Handhelds/comments/1eoa25l/needing_help_from_fellow_r36s_owners_i_have_just/
* https://www.reddit.com/r/R36S/comments/1emqh3b/new_sd_card_can_not_boot/
* https://discord.gg/retrohandhelds

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# R33S

Release date: 01 / 2024

The [R33S](https://www.youtube.com/watch?v=ph71tLt_YUw) is basically a R36S in a [Miyoo Mini+](https://www.youtube.com/watch?v=PfclsJzeyr0) shell. This means that this clone is more powerful than the MM+.

[<img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/cb621606-b7a1-45d5-a9fd-74a555525b45"  width="250" />](https://www.reddit.com/r/MiyooMini/comments/18re418/r33s_vs_miyoo_mini/)

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# R35S

Release date: 09 / 2023

Predecessor of the R36S. The [R35S](https://www.youtube.com/watch?v=sM7tBkRTWUY) is a bit shorter and has a different button layout than the R36S. 

[<img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/7348e57e-83e6-413a-8499-c9fcfcce3a63"  width="400" />](https://github.com/manster-zz/R36S-LINKS/assets/876960/7348e57e-83e6-413a-8499-c9fcfcce3a63)

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

# More Clones or Similar Devices

***

### Handheld Devices With The Rockchp RK3326 SoC

[<img src="https://manster-zz.github.io/RK3326/assets/logo.png"  width="300" />](https://manster-zz.github.io/RK3326/)

***

### R40S

Release date: 06 / 2024

A bad [Powkiddy RGB30](https://www.youtube.com/watch?v=_x74m1lbaEU) clone.

<a href='https://retrohandhelds.gg/r40s-first-impressions/'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/71d770be-6a13-4f48-80fa-cf6f0ef854f8"  width="300" /></a>

***

### R40S Pro

Release date: 07 / 2024

Exactly the same as the R36S aside from the rounded bottom. Not to confuse with the [R40S](https://github.com/manster-zz/R36S-LINKS/wiki/The-R36S#r40s).

<a href='https://www.youtube.com/watch?v=EjEzKeIpPHk'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/24cb2351-7b46-4330-9521-4a7d74a76706"  width="300" /></a>
<a href='https://www.youtube.com/watch?v=a77HkmPCSpU'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/6c32e040-6d6a-4c74-96c0-2c0ab8a07d03"  width="300" /></a>

***

### R50S

Release date: ? 

5-inch Horizontal device

<a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/7ad296b4-2008-40e4-8855-a89ff37d330f'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/7ad296b4-2008-40e4-8855-a89ff37d330f"  width="300" /></a>

<a href="https://www.youtube.com/watch?v=3u4qIIVUEL8" target="_blank"><img src="http://img.youtube.com/vi/3u4qIIVUEL8/0.jpg" alt="IMAGE ALT TEXT HERE" width="300" /></a>

***

## O30S

Horizontal device, board says R30S twice.

Release date: 07 / 2024

<table>
  <tr>
    <td><a href='https://github.com/manster-zz/R36S-LINKS/assets/876960/826b8abc-fe7a-4eb6-8850-d0c33a21fc25'><img src="https://github.com/manster-zz/R36S-LINKS/assets/876960/826b8abc-fe7a-4eb6-8850-d0c33a21fc25"  width="300" /></a></td>
    <td><a href="https://www.youtube.com/watch?v=T89W3hx8vJo" target="_blank"><img src="http://img.youtube.com/vi/T89W3hx8vJo/0.jpg" alt="IMAGE ALT TEXT HERE" width="300" /></a></td>
    <td><a href='https://www.youtube.com/watch?v=ZnnaYYJaiP8'><img src="http://img.youtube.com/vi/ZnnaYYJaiP8/0.jpg"  width="300" /></a></td>
  </tr>
</table>

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

|:arrow_left: Previous Page: [Home](https://github.com/manster-zz/R36S-LINKS/wiki)       |              ⬆️ <a href="#page-top">Back to top</a>              |:arrow_right: Next Page: [R36S Buying Guide](https://github.com/manster-zz/R36S-LINKS/wiki/R36S-Buying-Guide)
|---------------------------|---------------------------|---------------------------|