# Firmware and SD Card Test

> [!IMPORTANT]
> Some inconsistencies here were probably caused due to different settings during the test.

***


### Firmwares
* AmberELEC-RG351MP.aarch64-prerelease-20240804_1341.img
* ArkOS_R35S-R36S_v2.0_07042024.img ([Community Maintained Image](https://github.com/manster-zz/R36S-LINKS/wiki/Custom-Firmware-%E2%80%90-Operating-System-(OS)#arkos-community-maintained-image))
* Lakka-OdroidGoAdvance.arm-3.7.4-rg351mp.img
* ROCKNIX-RK3326.aarch64-20240702.img

### microSD Cards

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/5786849f-a743-4578-aba4-98fd1bbd5a39"  height="70" /></td>
    <td>Samsung EVO Select (2021) 128GB, microSD UHS-I U3, MB-ME128KA/EU</td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/2d0851b6-2b32-4a62-a73d-60528039a963"  height="70" /></td>
    <td>SanDisk Ultra 32GB, SDSQUNC-032G Micro SDHC Ultra Class 10 UHS-I</td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/6017239c-b2b6-4984-a8d6-00a7b50b6de9"  height="70" /></td>
    <td>Verbatim Premium 16 GB, SDSQUNC-032G Micro SDHC Ultra Class 10 UHS-I</td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/5d7862cf-af85-4b03-8167-cdb124790529"  height="70" /></td>
    <td>Samsung EVO 32GB, MicroSDXC UHS-I Grade 1 Class 10</td>
  </tr>
</table>

### Emulator and roms
Fast-Forward performance with standard settings and without frameskip.
* GBA - gpSP core
     * Pokemon - FireRed Version (USA, Europe)
* SNES - Supafaust core
     * Super Mario World (USA)

### Device
Transparent black R36S. Original display.  Sold By: YYDZ GAME Store (2024-03-19)

***

# Dual SD Card Setup
<table><thead>
  <tr>
    <th>Firmware<br></th>
    <th>TF1 (OS)</th>
    <th>TF2 (Roms) <sup>1</sup></th>
    <th>Boot time</th>
    <th>GBA</th>
    <th>SNES</th>
  </tr></thead>
<tbody>
  <tr>
    <td>AmberELEC</td>
    <td><img src="https://github.com/user-attachments/assets/6017239c-b2b6-4984-a8d6-00a7b50b6de9"  height="70" /></td>
    <td><img src="https://github.com/user-attachments/assets/5786849f-a743-4578-aba4-98fd1bbd5a39"  height="70" /></td>
    <td>33s</td>
    <td>395 FPS</td>
    <td>130 FPS</td>
  </tr>
  <tr>
    <td>AmberELEC</td>
    <td><img src="https://github.com/user-attachments/assets/2d0851b6-2b32-4a62-a73d-60528039a963"  height="70" /></td>
    <td><img src="https://github.com/user-attachments/assets/5786849f-a743-4578-aba4-98fd1bbd5a39"  height="70" /></td>
    <td>33s</td>
    <td>397 FPS</td>
    <td>130 FPS</td>
  </tr>
  <tr>
    <td>ArkOS</td>
    <td><img src="https://github.com/user-attachments/assets/6017239c-b2b6-4984-a8d6-00a7b50b6de9"  height="70" /></td>
    <td><img src="https://github.com/user-attachments/assets/5786849f-a743-4578-aba4-98fd1bbd5a39"  height="70" /></td>
    <td>16s</td>
    <td>405 FPS</td>
    <td>140 FPS</td>
  </tr>
  <tr>
    <td>ArkOS</td>
    <td><img src="https://github.com/user-attachments/assets/2d0851b6-2b32-4a62-a73d-60528039a963"  height="70" /></td>
    <td><img src="https://github.com/user-attachments/assets/5786849f-a743-4578-aba4-98fd1bbd5a39"  height="70" /></td>
    <td>16s</td>
    <td>410 FPS</td>
    <td>143 FPS</td>
  </tr>
</tbody></table>

<sup>1</sup> Samsung EVO Select (2021) loaded with 1393 games


***

# Single Card Setup

<table><thead>
  <tr>
    <th>Firmware<br></th>
    <th>TF1 (OS)</th>
    <th>Boot time</th>
    <th>GBA</th>
    <th>SNES</th>
  </tr></thead>
<tbody>
  <tr>
    <td>AmberELEC</td>
    <td><img src="https://github.com/user-attachments/assets/6017239c-b2b6-4984-a8d6-00a7b50b6de9"  height="70" /></td>
    <td>28s</td>
    <td>385 FPS</td>
    <td>150 FPS</td>
  </tr>
  <tr>
    <td>AmberELEC</td>
    <td><img src="https://github.com/user-attachments/assets/2d0851b6-2b32-4a62-a73d-60528039a963"  height="70" /></td>
    <td>28s</td>
    <td>395 FPS</td>
    <td>150 FPS</td>
  </tr>
  <tr>
    <td>AmberELEC</td>
    <td><img src="https://github.com/user-attachments/assets/5786849f-a743-4578-aba4-98fd1bbd5a39"  height="70" /></td>
    <td>24s</td>
    <td>385 FPS</td>
    <td>150 FPS</td>
  </tr>
  <tr>
    <td>ArkOS</td>
    <td><img src="https://github.com/user-attachments/assets/6017239c-b2b6-4984-a8d6-00a7b50b6de9"  height="70" /></td>
    <td>15s</td>
    <td>470 FPS <sup>1</sup></td>
    <td>140 FPS</td>
  </tr>
  <tr>
    <td>ArkOS</td>
    <td><img src="https://github.com/user-attachments/assets/2d0851b6-2b32-4a62-a73d-60528039a963"  height="70" /></td>
    <td>15s</td>
    <td>415 FPS</td>
    <td>140 FPS</td>
  </tr>
  <tr>
    <td>ArkOS</td>
    <td><img src="https://github.com/user-attachments/assets/5786849f-a743-4578-aba4-98fd1bbd5a39"  height="70" /></td>
    <td>15s</td>
    <td>405 FPS</td>
    <td>140 FPS</td>
  </tr>
  <tr>
    <td>Lakka</td>
    <td><img src="https://github.com/user-attachments/assets/2d0851b6-2b32-4a62-a73d-60528039a963"  height="70" /></td>
    <td>15s</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ROCKNIX</td>
    <td><img src="https://github.com/user-attachments/assets/2d0851b6-2b32-4a62-a73d-60528039a963"  height="70" /></td>
    <td>32s</td>
    <td></td>
    <td></td>
  </tr>
</tbody>
</table>

<sup>1</sup> was probably caused by some different setting

***

# Stock SD Cards
Boot process is fast. Very poor GBA performance.

<table><thead>
  <tr>
    <th>Firmware<br></th>
    <th>TF1 (OS)</th>
    <th>TF2 (Roms)</th>
    <th>Boot time</th>
    <th>GBA</th>
    <th>SNES</th>
  </tr></thead>
<tbody>
  <tr>
    <td>ArkOS 04242024</td>
    <td>64GB - 15077 games</td>
    <td>❌</td>
    <td>20s</td>
    <td>180</td>
    <td>144</td>
  </tr>
  <tr>
    <td>ArkOS 04232022</td>
    <td>64GB - 15086 games</td>
    <td>❌</td>
    <td>16s</td>
    <td>180</td>
    <td>133</td>
  </tr>
  <tr>
    <td>ArkOS 04232022</td>
    <td>32GB</td>
    <td>64GB - 15092 games</td>
    <td>18s</td>
    <td>180 FPS</td>
    <td>134 FPS</td>
  </tr>
  <tr>
    <td>ArkOS 04232022</td>
    <td>stock SD 32GB</td>
    <td><img src="https://github.com/user-attachments/assets/5786849f-a743-4578-aba4-98fd1bbd5a39"  height="70" /> <sup>1</sup></td>
    <td>23s</td>
    <td>180 FPS</td>
    <td>134 FPS</td>
  </tr>
    <td>ArkOS</td>
    <td><img src="https://github.com/user-attachments/assets/6017239c-b2b6-4984-a8d6-00a7b50b6de9"  height="70" /></td>
    <td>stock SD 64GB - 15092 games</td>
    <td>18s</td>
    <td>400 FPS</td>
    <td>140 FPS</td>
  </tr>

</tbody>
</table>

<sup>1</sup> Samsung EVO Select (2021) loaded with 1393 games

***

# Misc stuff

### Themes
* Themes can affect the boot time.

### ArkOS
* Flashing the image with Rufus takes up to 10 minutes. Fastest was on Samsung EVO Select (2021) 128GB with 2min 10s.
* First Boot Process for ArkOS takes about 3-4 minutes.
* Using ArkOS on a 16GB card leaves 5.49GB of space in the EASYROMS partition.
* Using ArkOS on a 32GB card leaves 20.8GB of space in the EASYROMS partition.
* Fast-Forward speed of up to 900 FPS is possible in Pokemon - FireRed Version (USA, Europe) with the GBA - gpSP core.

### AmberELEC
* Flashing the image with Rufus takes about up to minutes. Fastest was on Samsung EVO Select (2021) 128GB with 50s.
* First Boot Process for AmberELEC takes about 1-2 minutes.
* Using AmberELEC on a 16GB card leaves GB of space in the GAMES partition.
* Using AmberELEC on a 32GB card leaves 22.7GB of space in the GAMES partition.
* Fast-Forward speed of up to 650 FPS is possible in Pokemon - FireRed Version (USA, Europe) with the GBA - gpSP core.