# Introduction

### Requirements

- Archiving tools (p7zip) sabe q vegas es aqui
- The latest GPU drivers (either [Nvidia](https://www.nvidia.com/Download/index.aspx), [AMD](https://www.amd.com/en/support) or [Intel](https://www.intel.com/content/www/us/en/search.html#q=&sort=relevancy&f:@tabfilter=[Downloads]&f:@stm_10385_en=[Graphics])).
- [WineHQ](https://www.winehq.org/)
- A [Nexus Mods](https://users.nexusmods.com/register) account

# Setup 
## Creating the enviroment
Let's start by creating a **wine prefix**, an isolated environment where we will install and configure all the necessary dependencies required to run the game.

```
mkdir FalloutNV
```
You can choose any directory you prefer. **If possible install it on a SSD**.
> Installing the game on an SSD can significantly reduce loading times and help minimize stuttering.

Now we will turn that directory into a wine prefix:
```
WINEPREFIX="/path/FalloutNV" winecfg
```
Once the `winecfg` window appers the prefix is created and you can close the window.

## Preparation
Let's start by installing the **Core Fonts** and **Tahoma** as an example since many Windows applications rely on Microsoft's default fonts for proper text rendering.
```
WINEPREFIX="/path/FalloutNV" winetricks --force corefonts tahoma
```
### Installing VC++ Redistributables

Most engine mods and tools require Visual C++ Redistributables to be installed. **Winetricks** provides a quick and safe way to install all of them.

```
WINEPREFIX="/path/FalloutNV" winetricks -q --force \
    vcrun2005 \
    vcrun2008 \
    vcrun2010 \
    vcrun2012 \
    vcrun2013 \
    vcrun2015 \
    vcrun2017 \
    vcrun2019 \
    vcrun2022
```
### DXVK
DXVK converts Direct3D 9, 10, and 11 calls into Vulkan, allowing Windows games to run more efficiently through Wine on Linux.

Since we using [Artix Linux](https://artixlinux.org/) and we need to install from an [AUR](https://aur.archlinux.org/) repository we need to install a lightweight AUR package manager
```
sudo pacman -S trizen
```
Using trizen we going to download a compiled version of [DXVK](https://github.com/doitsujin/dxvk)
```
trizen -S dxvk-bin
```
To install DXVK in the wine prefix you need to locate the `setup_dxvk.sh` executable and run the following command;
```
WINEPREFIX="/path/" /usr/share/dxvk/setup_dxvk.sh install
```

## Installation
Extract the game archive to a temporary location:
```
unzip /path/Fallout.new.vegas.ultimate.edition.GOG.zip -d /path/
```
Now is time to run the installer
```
WINEPREFIX="/path/FalloutNV/" wine /path/Fallout.new.vegas.ultimate.edition.GOG/Fallout.new.vegas.ultimate.edition.GOG/setup_fallout_new_vegas_1.4.0.525_\(12010\).exe
```
1. Accept the eula.
2. Click **Options** and uncheck the "Create desktop icon""
3. Install
> **Do not launch** once finished.
## Post-Installation
### Key Terminology

Once the game is installed, there are two folders from it that will be referred to in the guide often:

- `Root` folder: Where the game is installed.
```
/path/FalloutNV/drive_c/GOG\ Games/Fallout\ New\ Vegas/
```
(unless you manually changed the installation path). 

- `Data` folder: Where all of the game's assets are located.

```
/path/FalloutNV/drive_c/GOG\ Games/Fallout\ New\ Vegas/Data/
```

### Generating Fresh INI Files

1. Run the game from through `FalloutNVLauncher.exe`.
```
WINEPREFIX="/path/FalloutNV/" wine /mnt/storage/Games/FalloutNV/drive_c/GOG\ Games/Fallout\ New\ Vegas/FalloutNVLauncher.exe
```
2. Click OK to both pop-ups that say **Detecting Video Hardware**.
- If there aren't any pop-ups, navigate to `Documents\My Games\FalloutNV` and delete all INI files, then retry.
3. Click **OK** then **Exit**.

---

# Mod Organizer 2

Mod Organizer 2 (MO2) is an open source game mod manager, mainly used for Bethesda games known for its ease of use and its ability to keep the game's folder clean. 

## Installation

### Installing Mod Organizer 2

1. **Download Mod Organizer 2** from [here](https://www.nexusmods.com/site/mods/874).

2. Once the download has finished extract the file.
```
7z x Mod\ Organizer\ 2.5.2-ML1.5\ Installer-874-2-5-2-ML1-5-1723840995.7z
```
3. Run the installer.
```
WINEPREFIX="/path/FalloutNV/" wine ~/Downloads/'Mod Organizer 2.5.2-ML1.5.exe'
```
4. Accept the license, click **Next**.

5. When asked about the install location, change `MO2` to `Viva New Vegas` and click **Next**.

6. On the install components page, use defaults.

7. When asked about the Start Menu folder, change `Mod Organizer` to `Viva New Vegas` and click **Next**.

8. Don't create a Desktop shortcut - we will create our own later.

9. On the final page, click **Install**.

10. Once the installation is complete, ensure that **Launch Mod Organizer** is ticked and click **Finish**.

## Installation

### Configuring Mod Organizer 2

1. On the instance creation page, select **Create a portable instance**, click **Next**.

2. Select **New Vegas**, click **Next**.

3. Select **GOG**, click **Next**.

4. When asked about profile settings, **enable all options** and click **Next**.

5. Keep the **default location** file path.

6. On the next page, skip **Connect to Nexus**.

7. On the last page, select **Finish**.

8. If you see a pop-up called **Show tutorial?**, select **No**.

9. If you see a pop-up called **INI file is read-only**, select **Remember my choice** from the drop-down at the bottom then click **Clear the read-only flag**.

10. If you see a pop-up asking to delete a translation plugin, select **Yes**.

### Game Settings

1. Open the game launcher using the **Fallout Launcher** option in MO2.

2. Close the launcher.

---

# Utilities

## Manual Installations

The following mods, unlike most others, need to be installed directly into the game's **Root** folder, not through **Mod Organizer 2**.

Use the **Manual Download** and follow the instructions provided for each mod.  

### [New Vegas Script Extender (NVSE xNVSE)](https://github.com/xNVSE/NVSE/releases)

An updated version of the original NVSE, which extends the scripting capabilities of the game.

### Installation instructions

From the downloaded archive **extract everything** inside the game's **Root** folder.
```
7z x nvse_6_4_9.7z -o"/path/FalloutNV/drive_c/GOG Games/Fallout New Vegas/"
```
After proper install, your **Root** folder should look like this:
```
ls /path/FalloutNV/drive_c/GOG\ Games/Fallout\ New\ Vegas/
atimgpud.dll                    goggame-1454587428.ico          nvse_editor_1_4.pdb
binkw32.dll                     goggame-1454587428.info         nvse_loader.exe
Data/                           goggame-1454587428.script       nvse_loader.pdb
EULA.txt                        gog.ico                         nvse_steam_loader.dll
Fallout_default.ini             goglog.ini                      nvse_steam_loader.pdb
FalloutNV.exe                   high.ini                        Readme.txt
FalloutNV.ico                   Launch Fallout - New Vegas.lnk  ssce5432.dll
FalloutNVLauncher.exe           libvorbis.dll                   support.ico
Galaxy.dll                      libvorbisfile.dll               unins000.dat
GalaxyWrp.dll                   low.ini                         unins000.exe
GDFFalloutNV.dll                MainTitle.wav                   unins000.ini
Geck.exe                        medium.ini                      unins000.msg
GECKicon.ico                    nvse_1_4.dll                    VeryHigh.ini
GECKReadme.txt                  nvse_1_4.pdb                    webcache.zip
goggame-1454587428.hashdb       nvse_editor_1_4.dll
```
---

### [Vanilla BSAs Patcher](https://www.nexusmods.com/newvegas/mods/98738)

Decompresses archives for better loading time and fixes vanilla audio not playing.

### Installation instructions

- **Main Files** - Vanilla BSAs Patcher 

1. Extract the archive.
```
7z x Vanilla\ BSAs\ Patcher\ 98738\ 1.1.1\ 2026-08-16T08-11Z\ uUoQ9Ktw.7z
```
2. Run `Vanilla BSAs Patcher.exe`.
```
WINEPREFIX="/path/FalloutNV/" wine ~/Downloads/Vanilla\ BSAs\ Patcher.exe
```
3. The **Fallout: New Vegas** path should be filled by default. If it isn't, close the program and re-run your game launcher to generate the required registry key.

4. Default settings are recommended, but HDD users should disable decompression.

5. Click the **Patch** button.

6. Click ▶️ and wait for the program to finish, then exit.

---

### [Ultimate Edition ESM Fixes Remastered](https://www.nexusmods.com/newvegas/mods/92289)

Optimizes and fixes thousands of records across the base game and DLC plugins to increase performance and stability. 

### Installation instructions

- **Main Files** - Ultimate Edition ESM Fixes Remastered

1. Create an empty folder called **Fixed ESMs** inside MO2 **Mods** folder.
```
mkdir /path/FalloutNV/drive_c/Modding/Viva\ New\ Vegas/mods/"Fixed ESMs"
```
2. Extract the downloaded archive.
```
7z x Ultimate\ Edition\ ESM\ Fixes\ Remastered\ 92289\ 1.03\ 2026-06-13T09-21Z\ qtgvOCR8.7z
```
3. Run `Installer.exe`.
```
WINEPREFIX="/path/FalloutNV/" wine ~/Downloads/Installer.exe
```
4. The **Fallout: New Vegas** path should be filled by default (Root folder). If it isn't, close the program and re-run your game launcher to generate the required registry key.

5. Set the **Mod folder** path field to the one you created earlier.
```
C:\Modding\Viva New Vegas\mods\Fixed ESMs
```

6. Click **Install** and wait for the program to finish, then exit.

7. In Mod Organizer 2, press `F5` to refresh the left pane and **enable Fixed ESMs** by ticking its checkbox.

---

### [4GB Patcher](https://www.nexusmods.com/newvegas/mods/62552)

These patch allow the game to use up to 4GB of RAM and automatically load xNVSE. 

- **Main Files** - FNV4GB for Linux

1. Unzip the downloaded archive inside the game's **Root** folder.
```
unzip 'FNV4GB for Proton-62552-1-5-1627528808.zip' -d "/path/FalloutNV/drive_c/GOG Games/Fallout New Vegas/"
```
2. Make extracted file an executable.
```
chmod +x /path/FalloutNV/drive_c/GOG\ Games/Fallout\ New\ Vegas/FalloutNVPatcher
```
3. Now go into your **Root** folder.
```
cd /path/FalloutNV/drive_c/GOG\ Games/Fallout\ New\ Vegas/
```
4. Run **FalloutNVPatcher**.
```
./FalloutNVPatcher
```
You should get in return:
```
Patching FalloutNV.exe [GOG]...
FalloutNV.exe patched!
```
Also a file named **FalloutNV_backup.exe** should appear in the game's **Root** folder.

---

## Mod Organizer Installations

### Managed

From now on mods are ready to be installed according to the [instructions](https://vivanewvegas.moddinglinked.com/mo2.html#Instructions) earlier in the guide.

---

### Creating a Separator in MO2

1. Right-click the empty space in the left pane of MO2 and select **Create separator**.

2. Name the separator **Utilities**.

---

### [JIP LN NVSE Plugin](https://www.nexusmods.com/newvegas/mods/58277)

NVSE extension with new functions and many engine bug fixes. 

### Installation instructions

- **Main Files** - JIP LN NVSE Plugin
- **Main Files** - JIP LN Settings INI

---
### [JohnnyGuitar NVSE](https://www.nexusmods.com/newvegas/mods/66927)

Another NVSE extension similar to JIP LN. 

### Installation instructions

- **Main Files** - JohnnyGuitar NVSE
- **[JohnnyGuitar NVSE - INI Presets](https://www.nexusmods.com/newvegas/mods/86200)**

    - **Main Files** - JohnnyGuitar NVSE - All Tweaks Preset

---
### [ShowOff xNVSE Plugin](https://www.nexusmods.com/newvegas/mods/72541)

NVSE plugin adding new functions and engine-level tweaks & bugfixes. 

### Installation instructions

- **Main Files** - ShowOff NVSE
- **Optional Files** - ShowOff INI

---
### [NVTF - New Vegas Tick Fix](https://www.nexusmods.com/newvegas/mods/66537)

Fixes micro-stuttering, performance and allows playing at higher framerates (up to a safe maximum of ~120).

### Installation instructions

- **Main Files** - NVTF
- **Main Files** - NVTF - INI

---
### [kNVSE Animation Plugin](https://www.nexusmods.com/newvegas/mods/71336)

Resource for expanding and improving the game's limited animation system.

### Installation instructions

- **Main Files** - kNVSE

---
### [UIO - User Interface Organizer](https://www.nexusmods.com/newvegas/mods/57174)

Automatically ensures that multiple HUD extensions work together, as well as fixing many bugs and improving performance.

### Installation instructions

- **Main Files** - UIO - User Interface Organizer

---
### [hNVSE](https://www.nexusmods.com/newvegas/mods/85748)

An NVSE plugin that adds automatic region list merging, which reduces the amount of patching needed for mods that add new regions.

### Installation instructions

- **Main Files** - hNVSE

---
### [ITR NVSE](https://www.nexusmods.com/newvegas/mods/96922)

Another script extender plugin featuring new commands and event handlers, bug fixes, and tweaks.

### Installation instructions

- **Main Files** - itr nvse
- **Main Files** - itr nvse config

---
### [FNV Mod Limit Fix](https://www.nexusmods.com/newvegas/mods/68714)

Raises the game's file handle limit and improves performance/loading times, even if you are far below it.

### Installation instructions

- **Main Files** - MLF

---
### [Yvile's Crash Logger](https://www.nexusmods.com/newvegas/mods/82540)

A DLL that logs raw crash data.

### Installation instructions

- **Main Files** - Crash Logger

---
### [Improved Console (NVSE)](https://www.nexusmods.com/newvegas/mods/70801)

Enhances the console's abilities to be able to execute and print results from all available script commands. Full scripting support inside console, including creating variables and evaluating NVSE expressions (arrays, strings) for easy mod development and prototyping. Mouse wheel scrolling included too.

### Installation instructions

- **Main Files** - Improved Console

---
### [Console Paste Support](https://www.nexusmods.com/newvegas/mods/65906)

Adds Ctrl+V as a hotkey to paste into the in-game console, along with a few other helpful shortcuts.

### Installation instructions

- **Main Files** - Console Paste

---
### [Shader Loader - NVSE](https://www.nexusmods.com/newvegas/mods/87814)

Allows loading shaders from loose files.

### Installation instructions

- **Main Files** - Shader Loader - NVSE

---
### [ISControl Enabler and Ironsights adjuster](https://www.nexusmods.com/newvegas/mods/75417)

Dynamically adds ISControl node system animation support and easy per-weapon sights adjustment. 

###  Installation instructions

- **Main Files** - ISControl

---
### [No Exit to Main Menu](https://www.nexusmods.com/newvegas/mods/86136)

Removes the Pause Menu option for exiting to the Main Menu, helping prevent issues that can arise from starting a new game after exiting.

### Installation instructions

- **Main Files** - No Exit to Main Menu

---

## Game Configuration

### Custom INI

In this step we will take advantage of JIP LN NVSE's FalloutCustom.ini feature to improve performance and stability without affecting the main INIs. 

1. Click the <img width="32" height="32" alt="Tools" src="https://github.com/user-attachments/assets/05210e44-f1c6-4c31-995e-1aa61b7edf76" /> button at the top of MO2 and select **INI Editor**.

2. Select the **FalloutCustom.ini** tab, which should be blank.

3. Paste in the following:

```
; Value types (prefixes):
; i = integer (whole number)
; f = float (decimal number)
; s = string (text)
; b = boolean (0 = Off, 1 = On)

[Audio]
; Enables additional worker thread for minor performance improvement
bMultiThreadAudio=1

; Disables unnecessary copy operations performed on sound data
bUseAudioDebugInformation=0

; Increase audio file cache size to reduce loading stutter
iAudioCacheSize=16384
iMaxSizeForCachedSound=2048

[BackgroundLoad]
; Forces cell unload on fast travel to lessen memory usage
bSelectivePurgeUnusedOnFastTravel=1

; Reduces stutter when loading multiple NPCs
bBackgroundLoadLipFiles=1

[Controls]
; Disables mouse acceleration in menus
; Game does not have mouse acceleration for the camera
fForegroundMouseAccelBase=0
fForegroundMouseAccelTop=0
fForegroundMouseBase=0
fForegroundMouseMult=0

[Display]
; Enables Fullscreen mode for the best performance in D3D9
; Refer to the Performance Guide for more info
bFull Screen=1

; Use this for V-Sync control (the Launcher setting doesn't work)
; 0 = Off, 1 = On, Higher values toggle fractional V-Sync (not recommended, very laggy and disables Variable Refresh Rate)
iPresentInterval=1

; Forces highest texture quality so textures won't break if you had it set to anything lower
iTexMipMapSkip=0

; Disables actor shadows due to their low visual impact and high performance cost
bDrawShadows=0
iActorShadowCountInt=0
iActorShadowCountExt=0

; Camera FOV
fDefaultWorldFOV=75.0000
; Viewmodel FOV, values above 75 are not recommended
fDefault1stPersonFOV=55.0000
; Pip-Boy and terminal FOV
fPipboy1stPersonFOV=47.0

[General]
; Forces faster cell unload to lessen memory usage
bPreemptivelyUnloadCells=1

; Spreads AI and game logic updates across 2 threads for better performance
; Values above 3 don't change anything, and the setting has nothing to do with the number of CPU cores
iNumHWThreads=3

[Grass]
; Increases grass draw distance
fGrassStartFadeDistance=11200

; Ensures that 3.0 Vertex Shader is used.
; Allows drawing more grass with better performance
b30GrassVS=1

[Water]
; Disables full scene reflections for a massive performance boost
; Water will use reflect LOD instead of drawing the entire world twice
bForceHighDetailReflections=0

[BlurShaderHDR]
; Enables HDR rendering for proper lighting and shader support
bDoHighDynamicRange=1

[BlurShader]
; Disables SDR bloom shader, to prevent conflicting with HDR
bUseBlurShader=0

[PipBoy]
; Fixes flicker when opening Pip-Boy when its light is on
fLightEffectFadeDuration=400
```

> It is highly recommended to **avoid changing any other INI settings** not in the guide, and to avoid using tools like Bethini. You will realistically not need any other tweaks than the ones already in the guide.

---
### Testing Utilities

1. Restart MO2 (otherwise some plugins might fail to load).
```
WINEPREFIX="/path/FalloutNV/" wine /mnt/storage/Games/FalloutNV/drive_c/Modding/Viva\ New\ Vegas/ModOrganizer.exe
```
2. Install the [ML Utilities Checker](https://www.nexusmods.com/newvegas/mods/79358) with Mod Organizer 2, just like the previous mods.

3. Launch the game using the **New Vegas** option in MO2 (not **NVSE**).

<img width="1419" height="377" alt="Start Game" src="https://github.com/user-attachments/assets/90f2b9fe-153e-4ba4-9f86-65655b12ea09" />

4. Once the game has reached the main menu, wait a few seconds and you will see a message box from the Utilities Checker.

5. Close the game and disable the **ML Utilities Checker**.

---
### Performance boost

Some other mods will boost your game for a more smooth experience.

---
### [Cell Offset Generator - NVSE](https://www.nexusmods.com/newvegas/mods/92182)

This automated tool generates cell offsets on game startup, **massively reducing stutter** when loading new cells.
Without these offsets, the game has to scan all plugins to find cells, which can take a lot of time, especially if you have a lot of mods installed.

### Installation instructions

- **Main Files** - Cell Offset Generator - NVSE

---

# Bug Fixes

### Creating a Separator in MO2

1. Right-click the empty space in the left pane of MO2 and select **Create separator**.
2. Name the separator **Bug Fixes**.

---
### [Yukichigai Unofficial Patch - YUP](https://www.nexusmods.com/newvegas/mods/51664)

Fixes thousands of bugs with both the base game and DLCs.

### Installation instructions

- **Main Files** - YUP - Base Game and All DLC

---
### [Unofficial Patch NVSE Plus](https://www.nexusmods.com/newvegas/mods/71239)

Fixes many bugs like YUP, but takes advantage of NVSE and JIP LN.

### Installation instructions

- **Main Files** - Unofficial Patch NVSE Plus

---
### [Supplementary Fixes and Tweaks](https://www.nexusmods.com/newvegas/mods/98514)

Small collection of bug fixes and tweaks.

### Installation instructions

- **Main Files** - Supplementary Fixes and Tweaks

---
### [lStewieAl's Tweaks and Engine Fixes](https://www.nexusmods.com/newvegas/mods/66347)

Collection of many configurable quality of life improvements and bug fixes. Settings can be further enabled/disabled/tweaked in the new **Tweaks** section added to the main menu. 

### Installation instructions

- **Main Files** - Stewie Tweaks
- [Stewie Tweaks - VNV INI](https://github.com/ModdingLinked/Stewie-Tweaks-INIs/releases/latest)

---
### [lStewieAl's Engine Optimizations](https://www.nexusmods.com/newvegas/mods/80993)

Rewrites various slow functions in the game to decrease loading/saving time and improve general performance.

### Installation instructions

- **Main Files** - Engine Optimizations

---
### [Combat Lag Fix (NVSE)](https://www.nexusmods.com/newvegas/mods/71973)

Improves framerate in combat by fixing an engine bug that lowered framerate while attacking an enemy with a health-bar visible.


### Installation instructions

- **Main Files** - Fast Weapon Lag Fix

---
### [VATS Lag Fix](https://www.nexusmods.com/newvegas/mods/84823)

Fixes an issue that caused the game to wait around 1-2 seconds before showing hit percentages in some cases.

### Installation instructions

- **Main Files** - VATS Lag Fix

---
### [ActorCause Save Bloat Fix](https://www.nexusmods.com/newvegas/mods/80666)

Fixes a save bloating issue related to actors detecting the player, improving save/load speed and decreasing the size of save files by 15-30%. 

### Installation instructions

- **Main Files** - ActorCause Save Bloat Fix

---
### [Viewmodel Shake Fix - NVSE](https://www.nexusmods.com/newvegas/mods/84443)

Fix for massive shaking during aiming caused by floating point precision loss.

### Installation instructions

- **Main Files** - Viewmodel Shake Fix

---
### [Iron Sights Aligned](https://www.nexusmods.com/newvegas/mods/81933)

Fixes all iron sights on vanilla weapon meshes using ISControl Enabler.

### Installation instructions

- **Main Files** - Iron Sights Aligned

  - You will be prompted with a FOMOD installer:

    <ol type="1">
      <li>Yukichigai's Unofficial Patch</li>
      <br>
      <li>Install option 2</li>
    </ol>

---
### [New Vegas Mesh Improvement Mod - NVMIM](https://www.nexusmods.com/newvegas/mods/74295)

Optimizations and fixes for over one thousand meshes throughout the base game and DLCs.

### Installation instructions

- **Main Files** - New Vegas Mesh Improvement Mod

- [Viva New Vegas Resources](https://www.nexusmods.com/newvegas/mods/79358)

   - **Miscellaneous Files** - NVMIM - YUP Patch

---
### [skinned mesh improvement mod](https://www.nexusmods.com/newvegas/mods/82042)

Optimizes and fixes armors, characters and creatures.

### Installation instructions

- **Main Files** - skinned mesh improvement mod

  - You will be prompted with a FOMOD installer:

    <ol type="1">
      <li>FNV Ultimate Edition</li>
      <br>
      <li>Install option 2</li>
    </ol>

---
### [PipBoyOn Node Fixes](https://www.nexusmods.com/newvegas/mods/81775)

Fixes multiple Pip-Boy:on nodes in the armor meshes.

### Installation instructions

- **Main Files** - PipBoyOn Node Fixes SMIM

---
### [Meshes and Collision - Totally Enhanced Nifs (MAC-TEN)](https://www.nexusmods.com/newvegas/mods/83815)

Fixes dozens of meshes across the base game and DLCs.

### Installation instructions

- **Main Files** - MAC-10

---
### [Items Transformed - Enhanced Meshes (ITEM)](https://www.nexusmods.com/newvegas/mods/85622)

Fixes even more meshes.

### Installation instructions

- **Main Files** - ITEM

---
### [Climate Control NVSE](https://www.nexusmods.com/newvegas/mods/77205)

Fixes bugs and adds utilities for weather mods.

### Installation instructions

- **Main Files** - Climate Control NVSE

---
### [Misc Audio Tweaks and Fixes](https://www.nexusmods.com/newvegas/mods/77073)

A collection of tweaks for certain audio files to fix popping issues and other annoyances.

### Installation instructions

- **Main Files** - Assorted Voice Popping Fixes

- **Main Files** - Elijah Missing Distortion Fix

---
### [Fallout Alpha Rendering Tweaks - NVSE](https://www.nexusmods.com/newvegas/mods/80316)

Fixes some alpha rendering issues like broken effects when using transparency multisampling.

### Installation instructions

- **Main Files** - Fallout Alpha Rendering Tweaks

---
### [External Emittance Fix - NVSE](https://www.nexusmods.com/newvegas/mods/80443)

Fixes incorrect exterior emittance handling which leads to particles being black.

### Installation instructions

- **Main Files** - External Emittance Fix

---
### [LOD Fixes and Improvements - NVSE](https://www.nexusmods.com/newvegas/mods/84171)

Removes LOD limits, improves its quality and fixes some bugs related to it, like broken water LOD culling.

### Installation instructions

- **Main Files** - LOD Fixes and Improvements

- **Main Files** - LOD Fixes and Improvements - INI

---
### [LOD Flicker Fix - NVSE](https://www.nexusmods.com/newvegas/mods/91705)

Fixes flickering objects caused by lack of depth buffer precision.

### Installation instructions

- **Main Files** - LOD Flicker Fix - NVSE

---
### [Vanilla Plus Terrain](https://www.nexusmods.com/newvegas/mods/92519)

Improves terrain shading by adding specular lighting, per-pixel fog, and ups the pointlight limit from 3 to 24.

### Installation instructions

- **Main Files** - Vanilla Plus Terrain

- **ptional Files** - Vanilla Plus Terrain - Textures

---
### [Strip Lights Region Fix](https://www.nexusmods.com/newvegas/mods/73596)

Fixes a vanilla issue about the Strip lights not showing in certain parts of the map.

### Installation instructions

- **Main Files** - Strip Lights Region Fix

---
### [3rd Person Animation Fixpack](https://www.nexusmods.com/newvegas/mods/85198)

Fixes most animation bugs in 3rd person. 

### Installation instructions

- **Main Files** - 3rd Person Animation Fixpack

---
### [Third Person Aim Fix NVSE](https://www.nexusmods.com/newvegas/mods/96007)

Fixes shots not hitting the crosshair in 3rd person.

### Installation instructions

- **Main Files** - Third Person Aim Fix

### [Muzzle Flash Light Fix - NVSE](https://www.nexusmods.com/newvegas/mods/81201)

Fixes muzzle flash lights not being culled after shot, leading to game still using them for illumination.

### Installation instructions

- **Main Files** - Muzzle Flash Light Fix

---
### [Viewmodel Shading Fix - NVSE](https://www.nexusmods.com/newvegas/mods/84781)

Fixes totally wrong specular lighting, and lack of muzzle flash lights on viewmodel.

### Installation instructions

- **Main Files** - Viewmodel Shading Fix - NVSE

---
### [Blood Decal Flashing Fix](https://www.nexusmods.com/newvegas/mods/87830)

Fixes color overflow in blood decal shaders, which caused colorful flashes on Nvidia DXVK or other GPUs.

### Installation instructions

- **Main Files** - Blood Decal Flashing Fix

---
### [Depth of Field Fix - NVSE](https://www.nexusmods.com/newvegas/mods/81200)

Fixes depth of field effects bleeding over onto player's viewmodel.

### Installation instructions

- **Main Files** - Depth of Field Fix

---
### [Depth Resolve - NVSE](https://www.nexusmods.com/newvegas/mods/93991)

Greatly improves both CPU and GPU performance when DoF (underwater, dialogue, kill cams) is used by resolving the depth buffer instead of rendering a new "fake" one. It also provides a crucial requirement for other effects.

### Installation instructions

- **Main Files** - Depth Resolve - NVSE

---
### [Landscape Disposition Fix](https://www.nexusmods.com/newvegas/mods/73937)

Fixes several hundred vanilla misplaced objects.

### Installation instructions

- **Main Files** - Landscape Disposition Fix

---
### [Vanilla Placement Fixes](https://www.nexusmods.com/newvegas/mods/90593)

Fixes hundreds of clipping/floating/misaligned objects.

### Installation instructions

- **Main Files** - Placement Fixes

---
### [Mostly Fixed FaceGen Tints (NV or TTW)](https://www.nexusmods.com/newvegas/mods/71577)

Fixes the odd skin color you'll see on NPCs, including the player.

### Installation instructions

- **Main Files** - FaceGen Tint Fixes for NV

---
### [Narrative-Consistent Gameplay Tweaks](https://www.nexusmods.com/newvegas/mods/98584)

Fixes various narrative and logical inconsistencies between dialogue and gameplay.

### Installation instructions

- **Main Files** - Narrative Consistent Gameplay Tweaks

---
# Base Finish

### Applying the Load Order

The final step is to apply the load order of installed plugins. The guide comes with a premade load order file, which ensures all mods are being loaded in correct order, with all conflicts accounted for.

1. **Download** the VNV Load Order from [here](https://raw.githubusercontent.com/ModdingLinked/Viva-New-Vegas/refs/heads/main/files/loadorder.txt).

2. Go to your MO2 **profile folder**.
```
cd /path/FalloutNV/drive_c/Modding/Viva\ New\ Vegas/profiles/Default/
```

3. Remove the already existing **loadorder.txt** and move the one we downloaded to the directory.
```
rm loadorder.txt
mv ~/Downloads/loadorder.txt .
```

4. Press **F5** while you are on MO2 without any menu open.

---
### Running the game

Due to the way Mod Organizer 2 works, running programs through it is a requirement in order to load mods. This is done in the **top-right corner** of the manager, where the program to run is chosen. Here, **select New Vegas**.

For the sake of convenience you may also **create a shortcut** (right below the Run button) so that you won't have to manually open MO2 each time before playing.

---

## VNV Extended

The next pages are part of the Viva New Vegas Extended portion of the guide, which is **not required in order to play**. This section includes:

- UI and QoL improvements.

- More gameplay features and improvements to get the game up to speed with more recent titles.

- New and restored content, along with enhancements to the DLCs.

- Overhauled balance and game mechanics.

- Improvements to NPC faces, new animations, visual fixes, and overhauled lighting and weathers.

---
# User Interface

### Creating a Separator in MO2

1. Right-click the empty space in the left pane of MO2 and select *Create separator*.

2. Name the separator **User Interface**.

---
### [The Mod Configuration Menu](https://www.nexusmods.com/newvegas/mods/42507)

Allows select mods to be configured via a single in-game menu.

### Installation instructions

- **Main Files** - The Mod Configuration Menu (XML FOMOD)

---
### [MCM Extender](https://www.nexusmods.com/newvegas/mods/93642)

Improves the MCM by adding quality-of-life features, script-free menu creation, support for Scriptrunner MCMs, bug fixes, and more.

### Installation instructions

- **Main Files** - MCM Extender

---
### [Vanilla UI Plus](https://vivanewvegas.moddinglinked.com/files/Vanilla%20UI%20Plus%20New%20Vegas%209.48.7z)

Improves the user interface without compromising the original style.

---
### [UI Improvements](https://www.nexusmods.com/newvegas/mods/96240)

Quality of life UI features, improvements, and a few bug fixes.

### Installation instructions

- **Main Files** - UI Improvements

<ol type="1">
  <li>FNV Ultimate Edition</li>
  <br>
  <li>Install option 2</li>
  <br>
  <li>Once the mod has been installed, double-click it in the left pane of MO2.</li>
  <br>
  <li>In the <strong>INI Files</strong> tab, open <code>config\UII_Config.ini</code>.</li>
  <br>
  <li>Set <strong>ExpandedAttributeInfo</strong> and <strong>ExpandedSkillInfo</strong> to <strong>0</strong>, fixing stutter.</li>
</ol>

---
### [PipBoy UI Tweaks](https://www.nexusmods.com/newvegas/mods/85343)

Assorted tweaks for the Pip-Boy UI.

### Installation instructions

- **Main Files** - PipBoy UI Tweaks

- **Main Files** - PipBoy UI Tweaks - INI

---
### [Clean Vanilla HUD](https://www.nexusmods.com/newvegas/mods/70001)

An HD remake of the vanilla interface.


### Installation instructions

- **Main Files** - Clean Vanilla Hud

  - You will be prompted with a FOMOD installer:

    1. Install

---
### [Clean Companion Wheel](https://www.nexusmods.com/newvegas/mods/70486)

Cleans up all of the smudgy icons and the textures surrounding the Companion Wheel while retaining the original design.

### Installation instructions

- **Main Files** - Clean Companion Wheel 256x256 Edition

---
### [High Res Local Maps](https://www.nexusmods.com/newvegas/mods/77963)

Increases the resolution of local maps to a configurable target resolution.

### Installation instructions

- **Main Files** - High Res Local Maps

---
### [High Resolution Screens](https://www.nexusmods.com/newvegas/mods/77989)

Increases the render resolution of in-game screens (Pip-Boy, terminals, character creation menu) to match game's screen resolution.

### Installation instructions

- **Main Files** - High Resolution Screens

---
### [Faster Main Menu](https://www.nexusmods.com/newvegas/mods/67811)

Makes the game's main menu load faster.

### Installation instructions

- **Main Files** - Faster Main Menu

---
### [Menu Search](https://www.nexusmods.com/newvegas/mods/81743)

Add Ctrl-F to search in Pip-Boy, Container, Barter, Recipe, Levelup Perks and Save/Load menus.

### Installation instructions

- **Main Files** - lStewieAl - Menu Search

---
### [JIP Improved Recipe Menu ESPless](https://www.nexusmods.com/newvegas/mods/75920)

Makes the crafting menu easier, more efficient and less tedious to use.

### Installation instructions

- **Main Files** - JIP Improved Recipe Menu ESPless

---
### [Sleep Wait Hardcore Needs](https://www.nexusmods.com/newvegas/mods/85148)

The Sleep and Wait menus will show the amount of H2O, FOD, and SLP to be gained or lost based on the time selected.

### Installation instructions

- **Main Files** - Sleep Wait Hardcore Needs

---

# Content

### Creating a Separator in MO2

1. Right-click the empty space in the left pane of MO2 and select **Create separator**.

2. Name the separator **Content**.

---
### [The Living Desert](https://www.nexusmods.com/newvegas/mods/64623)

Adds hundreds of new NPCs and scripted events that make the world feel much more alive and reactive.

### Installation instructions

- **Main Files** - The Living Desert Main File

- **Main Files** - The Living Desert .ini

---
### [Better Brotherhood](https://www.nexusmods.com/newvegas/mods/75031)

Tweaks to make the Mojave Brotherhood a better faction, including more sources of fame, fixed ending slide conditions, additional repair services, improved diversified leveled lists, and a new weapon.

### Installation instructions

- **Main Files** - Better Brotherhood

---
### [Goodies](https://www.nexusmods.com/newvegas/mods/91028?tab=files&file_id=1000174253)

Large collection of restored content, consistency fixes, integrated content, and "gray area" bug fixes.

### Installation instructions

- **Main Files** - Goodies 

  - You will be prompted with a FOMOD installer:

    1. Better Brotherhood (only if you installed [Better Brotherhood](https://vivanewvegas.moddinglinked.com/content.html#BetterBrotherhood))
    
    2. Install

- [Goodies INI](https://www.nexusmods.com/newvegas/mods/91028?tab=files&file_id=1000169376)
  
  1. In the **INI Files** tab, open `config\Goodies.ini`
  
  2. Set **bOnFireLines** and **bOnFireAnim** to **0**.
  
  3. Save your changes.

- [Viva New Vegas Resources](https://www.nexusmods.com/newvegas/mods/79358)

  - **Main Files** - Goodies - Jacobstown Water Fix

---

# Gameplay

---

### Creating a Separator in MO2

  1. Right-click the empty space in the left pane of MO2 and select **Create separator**.
    
  2. Name the separator **Gameplay**.

---
### [Agua Fria - JSawyer Redone](https://www.nexusmods.com/newvegas/mods/94767)

A reworked version of the original JSawyer rebalance. Among the large number of (configurable) changes, here are the highlights:

  - Lower starting Health and Carry Weight.
  
  - Slower leveling.
  
  - Lower level cap.
  
  - Rebalanced Hardcore mode.

### Installation instructions

- **Main Files** - Agua Fria

- **Main Files** - Agua Fria INI

---
### [Essential DLC Enhancements Merged](https://www.nexusmods.com/newvegas/mods/73803)

A merge of many gameplay improvements for the DLCs, all updated and fixed.

### Installation instructions

- **Main Files** - Essential DLC Enhancements Merged

---
### [JAM - Just Assorted Mods](https://www.nexusmods.com/newvegas/mods/66666)

Adds a highly configurable set of new modern features such as a quick loot menu, dynamic crosshair, sprinting, and more. Settings can be tweaked using the Mod Configuration Menu found in the in-game pause menu.


### Installation instructions

- **Main Files** - Just Assorted Mods

- [Viva New Vegas Resources](https://www.nexusmods.com/newvegas/mods/79358)
 
  - **Main Files** - JAM - VNV Configuration

- [JLM Grab Tweak](https://www.nexusmods.com/newvegas/mods/83847)

  - **Main Files** - JLM Grab Tweak

- [Clean Just Assorted Mods (JAM)](https://www.nexusmods.com/newvegas/mods/82724)

  - **Main Files** - Clean Just Assorted Mods

---
### [Enhanced Movement](https://www.nexusmods.com/newvegas/mods/85459)

A configurable movement expansion - featuring movement bug fixes, 1st person diagonal movement, enhanced sprint, enhanced sneak, enhanced leaning, animated prone framework, new animations, and more.

### Installation instructions

- **Main Files** - Enhanced Movement

- **Main Files** - Enhanced Movement INI

   1. Once the mod has been installed, double-click it in the left pane of MO2.
 
   2. In the **INI Files** tab, open `config/EnhancedMovement.ini`

   3. The recommended settings for VNV follow, but you're free to configure this differently: 

      - Set **iSprintSpeedBonus** to 50.

      - Set **fAgilitySpeedBonus** to 0.25.

      - Set **iCost_AP** to 0.

   4. Save your changes.

---
### [B42 Recoil - ESPless](https://www.nexusmods.com/newvegas/mods/90536)

Adds a fully configurable modern recoil implementation.

### Installation instructions

- **Main Files** - B42 Recoil

---
### [Manual Reload and Ammo Memory](https://www.nexusmods.com/newvegas/mods/65853)

Stop the player automatically reloading when the clip is emptied, and remember ammo types and counts for all player weapons.

### Installation instructions

- **Main Files** - Manual Reload and Ammo Count Memory

---
### [Better Caravan](https://www.nexusmods.com/newvegas/mods/81002)

Significantly improves the usability of the Caravan minigame. Optionally fixes AI bugs to make them a little smarter.

### Installation instructions

- **Main Files** - Better Caravan

---
### [Cookable Grenades](https://www.nexusmods.com/newvegas/mods/81678)

Holding a grenade before throwing it decreases its fuse.

### Installation instructions

- **Main Files** - lStewieAl - Cookable Grenades

---
### [Faster Sleep-Wait](https://www.nexusmods.com/newvegas/mods/66785)

Decreases the delay between hours while waiting or sleeping.

### Installation instructions

- **Main Files** - Faster Sleep Wait

---
### [Auto-Save Manager](https://www.nexusmods.com/newvegas/mods/67248)

Lightweight mod adding timed autosaves, save slots and incremental/full save hotkeys.

### Installation instructions

- **Main Files** - Save Manager

---
### [Bad Touch NVSE](https://www.nexusmods.com/newvegas/mods/83782)

Makes fire and shock hazards deal damage.

### Installation instructions

- [KEYWORDS](https://www.nexusmods.com/newvegas/mods/83088)

  - **Main Files** - KEYWORDS

- **Main Files** - Bad Touch NVSE

- **Optional Files** - Bad Touch NVSE - Minimalist Preset

---
# Visuals
---

### Creating a Separator in MO2

   1. Right-click the empty space in the left pane of MO2 and select **Create separator**.

   2. Name the separator **Visuals**.

---
### [Sunshine On My Shoulders](https://www.nexusmods.com/newvegas/mods/96215)

A vanilla+ weather overhaul with extensive configurability.

### Installation instructions

- **Main Files** - Sunshine On My Shoulders

- **Main Files** - Sunshine On My Shoulders INI

---
### [Atmospheric Lighting Tweaks (Interior Lighting for FNV and TTW)](https://www.nexusmods.com/newvegas/mods/79378)

Makes changes to Image Spaces and Lighting Templates to give interiors a more dynamic and atmospheric look.

### Installation instructions

- **Main Files** - Atmospheric Lighting Tweaks - FNV - YUP

---
### [Vanilla Plus Tonemapper](https://www.nexusmods.com/newvegas/mods/91500)

Gets rids of the worst cases of white blown outs.

### Installation instructions

- **Main Files** - Vanilla Plus Tonemapper

---
### [Vanilla Plus Particles](https://www.nexusmods.com/newvegas/mods/94073)

Improves particle and NoLighting effect shading by adding softness around intersections with other geometry (most notably terrain).

### Installation instructions

- **Main Files** - Vanilla Plus Particles

---
### [MoonlightNVSE](https://www.nexusmods.com/newvegas/mods/77683)

Fixes moonlight by making the moon the light caster instead of the sun.

### Installation instructions

- **Main Files** - MoonlightNVSE

---
### [High Resolution Water Fog - Water Aliasing Fix](https://www.nexusmods.com/newvegas/mods/78400)

Increases resolution of the water depth render target, significantly reducing aliasing.

### Installation instructions

- **Main Files** - High Resolution Water Fog

---
### [Simple Character Expansions](https://www.nexusmods.com/newvegas/mods/87763)

Overhauls the face of 170+ NPCs.

### Installation instructions

- **Main Files** - Simple Character Expansions

   - You will be prompted with a FOMOD installer: 

      1. YUP

      2. Goodies (only if you installed [Goodies](https://vivanewvegas.moddinglinked.com/content.html#Goodies))
 
      3. Install

---
### [DiaMoveNVSE Patched](https://www.nexusmods.com/newvegas/mods/78534)

Enables diagonal movements for the player.

### Installation instructions

- **Main Files** - DiaMoveNVSE Patched

   1. Once the mod has been installed, double-click it in the left pane of MO2.

   2. In the **INI Files** tab, open `NVSE/Plugins/DiaMoveNVSE.ini`

   3. Set **bEnableHeadTurn** to **false**.

   4. Set **fVanityModeXMult** and **fVanityModeYMult** to **30** and **10** respectively.

   5. Save your changes.

---
### [Smooth True Iron Sights Camera](https://www.nexusmods.com/newvegas/mods/69074)

Aim down sights without the camera snapping to place. Engine plugin, no esps or animation files - compatible with all animation mods.

### Installation instructions

- **Main Files** - Smooth True Ironsights

---
### [Anniversary Anim Pack](https://www.nexusmods.com/newvegas/mods/70158)

A simple weapon reanimation pack.

### Installation instructions

- **Main Files** - Anniversary Anim Pack

After installing Anniversary Anim Pack, you'll need to **reinstall Iron Sights Aligned** in order to patch the new animations. To do so, follow these steps:

1. Right-click **Iron Sights Aligned** under your list's **Bug Fixes** separator, then click **Reinstall Mod**.

   - If you cleared your downloads folder, you'll have to redownload the mod.

3. You will be prompted with a FOMOD installer:

   1. Anniversary Anim Pack

   2. Yukichigai's Unofficial Patch

   3. Install

4. Click **Replace** when prompted.

5. Move **Iron Sights Aligned** under **Anniversary Anim Pack**.

---
### [B42 Weapon Inertia](https://www.nexusmods.com/newvegas/mods/64335)

Gives weapons realistic inertia movement.

### Installation instructions

- **Main Files** - B42 Inertia - Scriptrunner

---
### [B42 Optics - ESPless](https://www.nexusmods.com/newvegas/mods/81641)

Replaces scopes with proper picture-in-picture ones.

### Installation instructions

- **Main Files** - B42 Optics

---
### [NV Compatibility Skeleton](https://www.nexusmods.com/newvegas/mods/68776)

Allows multiple mods that edit the skeleton mesh to work together, required for B42 Weapon Inertia.

### Installation instructions

- **Main Files** - NVCS Vanilla Weights

---
### [Special Series - LOD Noise Texture](https://www.nexusmods.com/newvegas/mods/92875)

Custom LOD noise texture that enhances and blends LOD terrain.

### Installation instructions

- **Main Files** - LODN 1.0

---
### [More Consistent Vanilla Rock Textures (Less Green Clifftops)](https://www.nexusmods.com/newvegas/mods/83515)

Makes the color of the canyon rubble and rock trim throughout most of the Mojave match better with the other meshes.

### Installation instructions

- **Main Files** - More Consistent Vanilla Rock Textures

---
### [Cloud Upgrade NVSE](https://www.nexusmods.com/newvegas/mods/79612)

Adds pseudo-animated clouds for horizons and panoramic cloud systems.

### Installation instructions

- **Main Files** - Cloud Upgrade

---
### [3D Rain](https://www.nexusmods.com/newvegas/mods/79652)

Replace the ugly 2D rain with a new 3D version. Rain no longer looks weird when you look up or down.

### Installation instructions

- **Main Files** - 3D Rain

---
### [Climate Control - Rain](https://www.nexusmods.com/newvegas/mods/79661)

Fixes rain not activating or deactivating correctly, as well as new sounds and textures.

### Installation instructions

- **Main Files** - Climate Control - Rain

- **Optional Files** - Climate Control - 3D Rain
