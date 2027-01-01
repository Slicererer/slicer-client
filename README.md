<div align="center">

<img src="img/logo.png" alt="" width="96" height="96">

# Slicer

**A free mod and launcher for Minecraft: Java Edition**

[**Website**](https://slicererer.github.io/slicer-client/) · [**Download for Windows**](https://github.com/Slicererer/slicer-client/releases/download/v1.0.0/SlicerSetup-1.0.0.exe) · [**All files**](https://github.com/Slicererer/slicer-client/releases/tag/v1.0.0) · [**Privacy**](https://slicererer.github.io/slicer-client/privacy.html)

[![Watch the trailer](trailer.jpg)](https://slicererer.github.io/slicer-client/#trailer)

*Watch the trailer on the website, or [7 Things Your Minecraft Is Missing](https://www.youtube.com/watch?v=1ZIesM_uK2A) on YouTube*

</div>

> [!NOTE]
> **Account sign-in works!** You can now sign in to the Slicer Launcher with the Microsoft account that owns your Minecraft: Java Edition. This is brand new, so if something goes wrong, please write to [slicercontact@proton.me](mailto:slicercontact@proton.me). The mod also works with the official launcher.

## What it does

**Slicer Client**, the mod

- **A HUD you can move:** FPS, coordinates, keystrokes, armor, potion effects and the current song. Drag each one to its place, make it larger, give it another color.
- **Zoom and freelook**
- **Claude, Spotify, YouTube and Netflix over your game.** Your world keeps running behind them. Music plays on when you close Spotify, and videos can move to a corner while you play.
- **Slicer Boost:** presets for slower computers
- **Sixteen modules**, and any of them can have a key of its own

**Slicer Launcher**

- Installs Minecraft versions from the first releases to today's, each in its own folder. Your normal `.minecraft` folder is not changed.
- Adds Fabric, Quilt, NeoForge or Forge, where they exist for that version
- Finds mods on Modrinth, installs them with everything they need, and updates them
- Finds damaged game files and downloads them again
- Brings the Java that each Minecraft version needs

| Put everything where you want it | Sixteen modules, one key |
| :---: | :---: |
| ![The HUD editor](img/editor.jpg) | ![The Slicer menu](img/menu.jpg) |
| **Ask Claude without leaving the game** | **Every version, each in its own folder** |
| ![A question box for Claude over the game](img/claude.jpg) | ![The list of versions in the launcher](img/launcher-versions.jpg) |

## Install

### The launcher, on Windows 10 and 11

1. Download [SlicerSetup-1.0.0.exe](https://github.com/Slicererer/slicer-client/releases/download/v1.0.0/SlicerSetup-1.0.0.exe).
2. Open it and select **Install**. You do not need to be an administrator.

If Windows says "Windows protected your PC", select **More info**, then **Run anyway**. Slicer has no paid code signing certificate. The [website](https://slicererer.github.io/slicer-client/#download) lists the checksum of the installer, so you can confirm that you have the real file.

### The launcher, on macOS 14 and newer

1. Download the zip for [Apple chips](https://github.com/Slicererer/slicer-client/releases/download/v1.0.0/SlicerLauncher-1.0.0-mac-apple.zip) (M1 and newer) or for [Intel](https://github.com/Slicererer/slicer-client/releases/download/v1.0.0/SlicerLauncher-1.0.0-mac-intel.zip).
2. Open it and move Slicer to your **Applications** folder.
3. Run this in Terminal, then open Slicer:

   ```sh
   xattr -dr com.apple.quarantine /Applications/Slicer.app
   ```

Without step 3, macOS says that Slicer is damaged. It is not: Slicer is not registered with Apple, and macOS stops such apps. The launcher was tested on a Mac, but playing Minecraft with it was not.

### The launcher, on Linux (64-bit Intel or AMD)

- **Ubuntu, Debian and Mint:** download and open the [.deb file](https://github.com/Slicererer/slicer-client/releases/download/v1.0.0/slicer-launcher_1.0.0_amd64.deb).
- **Any other Linux:** download the [.run file](https://github.com/Slicererer/slicer-client/releases/download/v1.0.0/SlicerLauncher-1.0.0-linux.run) and start it in a terminal, without sudo: `sh SlicerLauncher-1.0.0-linux.run`

### Only the mod, with the official launcher

1. Install the mod loader for your Minecraft version.
2. Take the Slicer file for that version and loader from the [table on the website](https://slicererer.github.io/slicer-client/#download), and put it into your `mods` folder. Quilt uses the Fabric file.
3. With Fabric or Quilt, also put [Fabric API](https://modrinth.com/mod/fabric-api) into that folder.
4. Start the game and press **Right Shift**.

## Versions the mod works with

| Minecraft | Fabric and Quilt | NeoForge | Forge |
| :--- | :---: | :---: | :---: |
| 1.20.5 to 26.4.1 | Yes | Yes | Yes, where Forge exists |
| 1.20.2 to 1.20.4 | Yes | Yes | No |
| 1.20 and 1.20.1 | Yes | No | No |

## Keys

| Key | Does |
| :--- | :--- |
| **Right Shift** | Opens the Slicer menu |
| **H** | Opens the HUD editor |
| **C** (hold) | Zoom, and the mouse wheel changes how close |
| **Left Alt** (hold) | Freelook |
| **G** | Claude |
| **M** | Spotify |
| **Y** | YouTube |
| **N** | Netflix |
| **J** and **K** | Play or pause Spotify, and next song |

You can change all of them in the menu under **Keybinds**.

## Good to know

- You need your own copy of Minecraft: Java Edition. There is no offline or cracked mode.
- You sign in to Microsoft, Spotify, YouTube, Netflix and Claude on their own pages. Slicer never sees your passwords. More in [Privacy](https://slicererer.github.io/slicer-client/privacy.html).
- The Spotify, YouTube, Netflix and claude.ai windows need Microsoft Edge or Google Chrome on Windows, and Chrome, Edge, Brave, Chromium or Firefox on Linux. A Mac needs nothing extra. On macOS and Linux they were tested with a test page only.
- This repository holds the website and the downloads, not the source code.

## License

**© 2026 Slicer Team. All Rights Reserved.** Slicer is free to download and use, and you may show it in your videos and streams. You may not sell it, upload its files somewhere else, or share changed versions. Please share the link to this page. The full text is in [LICENSE](LICENSE).

## Contact

Found a bug or have an idea? Write to [slicercontact@proton.me](mailto:slicercontact@proton.me). For a bug, please say which Minecraft version and mod loader you use.

---

Based on the fake client "Soup Client".

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**

Minecraft is a trademark of Microsoft. Spotify, YouTube, Netflix and Claude belong to their owners, who have no part in Slicer.
