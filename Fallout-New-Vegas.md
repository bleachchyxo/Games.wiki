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

# Installation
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
# Post-Installation
### Key Terminology

Once the game is installed, there are two folders from it that will be referred to in the guide often:

- `Root` folder: Where the game is installed.
```
/path/FalloutNV/drive_c/GOG\ Games/Fallout\ New\ Vegas/
```
(unless you manually changed the installation path). 

- `Data` folder: Where all of the game's assets are located.

```
GOG Games\Fallout New Vegas\Data
```

### Generating Fresh INI Files

1. Run the game from through FalloutNVLauncher.exe in the game files if you are using an offline copy.
2. Click OK to both pop-ups that say **Detecting Video Hardware**.
- If there aren't any pop-ups, navigate to `Documents\My Games\FalloutNV` and delete all INI files, then retry.
3. Click **OK** then **Exit**.

# Utilities

Use the **Manual Download** and follow the instructions provided for each mod. 

### [New Vegas Script Extender (NVSE xNVSE)](https://github.com/xNVSE/NVSE/releases/)
An updated version of the original NVSE, which extends the scripting capabilities of the game. 

1. Extract the downloaded archive and move **everything** to the game's **Root** folder.
```
7z x nvse_6_4_8.7z
cp -rf ./nvse_6_4_8/* "/your/prefix/path"
```

2. After proper install, your **Root** folder should look like this: 
```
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

> If you do not know what the **Root** folder is, read the [Key Terminology](https://github.com/bleachchyxo/Games/wiki/Fallout-New-Vegas#key-terminology).

### [FNV BSA Decompressor](https://www.nexusmods.com/newvegas/mods/65854)

Decompresses the vanilla BSA files to reduce loading times and stuttering. Can also fix certain sound effects not playing. 

- **Main Files** - FNV BSA Decompressor 

1. Extract the archive and run `FNV BSA Decompressor.exe`.
2. The **Fallout: New Vegas** and **Decompressed Archives** paths should be filled by default (Root folder and Data folder respectively). If they aren't, close the program and re-run your game launcher to generate the required registry key.
3. Click **Decompress**, wait for the process the finish, then exit the program once finished.

### [Ultimate Edition ESM Fixes Remastered](https://www.nexusmods.com/newvegas/mods/92289)

Optimizes and fixes thousands of records across the base game and DLC plugins to increase performance and stability.

- **Main Files** - Ultimate Edition ESM Fixes Remastered 
1. Create a directory called **Fixed ESMs** inside your **Wine prefix**.
2. Extract the archive and run `Installer.exe`
3. The **Fallout: New Vegas** path should be filled by default (Root folder). If it isn't, close the program and re-run your game launcher to generate the required registry key.
4. Set the **Mod folder** path field to the one you copied earlier.
5. Click **Install**, wait for the process the finish, then exit the program once finished.
6. Copy the **Fixed ESMs** content into the **Data** folder.

```
cp -r ./FixedESMs/* "/your/Data/Folder/path/"
```

### [4GB Patcher](https://www.nexusmods.com/newvegas/mods/62552)
- **Main Files** - FNV4GB for Linux
1. Extract the downloaded archive and move the executable file to the game's **Root** folder.
2. You need to give the executable permission `777`.
```
sudo chmod +x FalloutNVPatcher
```
3. Finally you need to run the file/
```
./FalloutNVPatcher
```

### [JIP LN NVSE Plugin](https://www.nexusmods.com/newvegas/mods/58277)
NVSE extension with new functions and many engine bug fixes. 

- **Main Files** - JIP LN NVSE Plugin

- **Main Files** - JIP LN Settings INI

1. Extract **JIP LN NVSE Plugin** and **JIP LN Settings INI** into the **Data** folder

directx winetricks d3dx9
