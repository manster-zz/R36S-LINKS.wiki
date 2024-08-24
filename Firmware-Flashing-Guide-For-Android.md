<a name="page-top"></a>

> [!NOTE]
> This guide is for flashing various Linux CFW distributions using an android device instead of needing a pc.

<sup>Tested on Huawei P30 Pro</sup>

## Hardware needed

<table>
  <tr>
    <td><a href='https://github.com/manster-zz/R36S-LINKS/wiki/Compatibility-Lists#sd-cards'>Good SD card</a></td>
    <td><img src="https://github.com/user-attachments/assets/d9044716-d74d-4601-a88d-1c892d94d4f6"  width="150"/></td>
  </tr>

  <tr>
    <td>SD card reader</td>
    <td><img src="https://github.com/user-attachments/assets/9032a9cd-6d2e-45f4-9d32-dbfe70498b10"  width="150"/></td>
  </tr>
  <tr>
    <td>USB-A to USB-C OTG adapter</td>
    <td><img src="https://github.com/user-attachments/assets/13cf9c01-b331-4a1f-89a3-84c97952f5d2"  width="150"/></td>
  </tr>
</table>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

## Apps needed

There are a lot of different apps for downloading, unzipping and the flashing process. Here's what I have used:

<table>
  <tr>
    <td>Browser</td>
    <td><a href='https://play.google.com/store/apps/details?id=org.mozilla.firefox&hl=en'><img src="https://github.com/user-attachments/assets/3e0f4691-642e-4bf4-affc-fde7ce11cf8a"  width="50"/> <a href='https://play.google.com/store/apps/details?id=org.mozilla.firefox&hl=en'>Firefox</a></a></td>
  </tr>
  <tr>
    <td>Zipping Tool</td>
    <td><a href='https://play.google.com/store/apps/details?id=com.rarlab.rar&hl=en'><img src="https://github.com/user-attachments/assets/25b2a608-6c64-40fd-b439-59919c808db5"  width="50"/></a> <a href='https://play.google.com/store/apps/details?id=com.rarlab.rar&hl=en'>RAR</a></td>
  </tr>
  <tr>
    <td>Flashing Tool</td>
    <td><a href='https://play.google.com/store/search?q=etchdroid&c=apps&hl=en'><img src="https://github.com/user-attachments/assets/bc513d09-0aa9-4bd1-99be-20a5a9e046fb"  width="50"/></a><a href='https://play.google.com/store/search?q=etchdroid&c=apps&hl=en'>EtchDroid</a></td>
  </tr>
</table>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

## Step-by-Step Guide

### 1) Make a Backup of your original SD card

:page_facing_up:**`rk3326-r35s-linux.dtb`** in the :file_folder:`BOOT` partition is the most important file. Below is shown this process with the Huawei Filemanager.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/35965299-a1b9-4a4f-a2c8-d3bca5723e73"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/e80b3399-366b-4b03-b723-38f14428f9de"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/f94cf0c7-41b9-4ce9-935c-8a7dba9002a2"  width="300"/></td>
  </tr>
</table>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

### 2) Download the firmware image

Go to the [Custom Firmware](https://github.com/manster-zz/R36S-LINKS/wiki/Custom-Firmware-%E2%80%90-Operating-System-(OS)) section on the wiki and download the latest image. The Panel 4 (V5) image is recommended (as of August 2024).

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/b6978278-9be6-4d8b-82c7-e62943df6353"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/934f1f59-680f-4fbd-a04e-0341918ef68a"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/c0dfdddb-e234-41af-96ba-c2ff4cd41571"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/c0f286a8-24b3-4318-b771-7404105a2b8c"  width="300"/></td>
  </tr>
</table>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

### 3) Unzip the downloaded file

Open RAR and follow the steps below.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/abff2049-35e4-4396-8a25-01b0fc532dcf"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/98d43164-27aa-4c2c-ba47-e0f0bca32f37"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/cf6cc31f-9b9d-48c7-a43c-a263012a0ab9"  width="300"/></td>
  </tr>
</table>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

### 4) "Flashing" the firmware to the SD card

Open EtchDroid and follow the steps below.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/1ca13427-b052-47b4-a33f-8d4bc24c831c"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/8d31ecc6-6417-4483-9d0b-653ab6bef0b7"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/707920d9-92b6-4947-a580-5340764e4757"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/9a9a3bc7-d86d-4aa0-95f9-95d37eae8724"  width="300"/></td>
  </tr>
</table>




<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/b52e741b-9809-4310-82cb-e4eed820599d"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/e3bc28bf-b58c-4fb2-a4ea-3e707d8d32c6"  width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/200c21f8-fef1-4805-9b20-27fd5e0a8067"  width="300"/></td>
  </tr>
</table>

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

### 5) First boot up

Insert the SD card in the TF1 slot of the R36S and boot up the device. Rom folders and other stuff will now be generated. This process takes about 5 minutes (wait till the EmulationStation menu is loaded). Now the SD card is ready and you can add your roms.

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

### 6) Gaming time

Have fun playing!

<img src="https://github.com/user-attachments/assets/2f09340d-29c6-42db-8b41-1ed597b23cbc"  width="300"/>

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

## Troubleshooting

### Black Screen

Replace the :page_facing_up:**`rk3326-r35s-linux.dtb`** file on the new card with the one you made a backup of in step 1.

### Other problems

Refer to the [Help section](https://github.com/manster-zz/R36S-LINKS/wiki/Problems-and-Troubleshooting#black-screen) on the wiki.

![t](https://github.com/user-attachments/assets/bb61c157-face-4cd0-85dc-47ea3a387fa6)

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

<table>
  <tr>
    <td>⬆️ <a href="#page-top">Back to top</a></td>
  </tr>
</table>
