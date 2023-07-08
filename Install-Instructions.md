# Install Instructions

Here are the instructions to install Mindful Optimized on various launchers.

## Supported

### [Prism Launcher](https://prismlauncher.org/)

1. Click `Add Instance`
2. Select `Modrinth` tab from the left
3. Select "Mindful Optimized"
4. Click `OK`
5. The modpack will now install.
6. Once installed, double-click the icon to play.

### [CurseForge Launcher](https://download.curseforge.com/#download-options)

1. Go to [the listing page](https://www.curseforge.com/minecraft/modpacks/Mindful-optimized/) on CurseForge
2. Click `Install`
3. Accept the prompt (if asked), the download should start in the launcher
4. To run the modpack, hover on the modpack icon and click `Play`
5. Once the Minecraft Launcher has opened, click `Play` again

Or with the launcher already open:

1. Select _Minecraft_ from the grid or sidebar
2. Search "Mindful Optimized"
3. Click `Install`
4. To run the modpack, hover on the modpack icon and click `Play`
5. Once the Minecraft Launcher has opened, click `Play` again

</details>

### [Minecraft Launcher](https://www.minecraft.net/en-us/download) (vanilla)

For macOS or Linux [you need Java](https://adoptium.net/) to run the Fabric Installer.

1. Download and install [Fabric Loader](https://fabricmc.net/use/) **version 0.14.21**
   * Remember that the _installer version_ doesn't matter, what matters is the _loader version_ that appears when you run the installer.
2. Open Minecraft Launcher, click `Installations`, then click 📂 on the Fabric installation
3. Go to [Releases]([Title](https://github.com/Mindful-Optimized/mindful-optimized/releases)) on Github
4. Click the topmost version, scroll down to "Assets" section
5. Click on Mindful.Optimized.FABRIC.-x.xx.x-vx.x.x.zip
   * If you see less than 10 mods in the zip, you downloaded the wrong version.  
   
6. Open the zip file, Copy **all folders** from zip's _minecraft_ folder to your _.minecraft_ folder; if asked - replace the files
    * Your vanilla options like selected resource packs, language, keybinds will be reset but you can reapply them later.
7.  Launch the installed Fabric profile
8.  If you now see "Mindful Optimized vx.x.x" in the right bottom corner, you're done!

## Not supported

### Modrinth app

Mindful Optimized is [available on Modrinth](https://modrinth.com/modpack/Mindful-optimized), but Modrinth's own official launcher is currently in early alpha. When it gets released, it will be supported.
For now, see [Prism Launcher](#prism-launcher) for a different launcher that also downloads from Modrinth.

### PolyMC

**[PolyMC is compromised](https://github.com/Mindful-Optimized/Mindful-optimized/issues/496) and you should uninstall it immediately!**

To migrate to Prism Launcher (a safe fork of PolyMC), follow these instructions:

1. Uninstall PolyMC
2. Install [Prism Launcher](https://prismlauncher.org/)
3. Launch it and pay attention to the prompt you get:
    1. > It looks like you used PolyMC before. Do you want to migrate your data to the new location of Prism Launcher?
         * Click `Yes` and the migration will complete.
    2. > It looks like you used PolyMC on Windows before. Do you want to migrate your data to the new location of Prism Launcher?
         * Click `Yes` and the migration will complete.
    3. > Old data from PolyMC was found, but you already have existing data for Prism Launcher. Sadly you will need to migrate yourself. Do you want to be reminded of the pending data migration next time you start Prism Launcher?
        * Click `No` and follow the manual migration instructions below.
4. If needed, [update](update-instructions.md#prism-launcher) or [install](install-instructions.md#prism-launcher) the modpack again
5. To run the modpack, double-click the Mindful Optimized icon

<details>
  <summary>Manual migration</summary>

  1. Close Prism Launcher
  2. Go to one of these directories according to your operating system:
      - Portable (Windows/Linux): `PolyMC/instances`
      - Windows: `%APPDATA%/PolyMC/instances`
      - macOS: `~/Library/Application Support/PolyMC/instances`
      - Linux: `~/.local/share/PolyMC/instances`
  2. Select all the files and folders in the instances folder, right-click on one of them, and select `Copy`
  3. Open Prism Launcher, click `Folders`, then `View Instance Folder`
  4. Once your instance folder has opened, right-click anywhere and select `Paste`
  5. Close Prism Launcher and reopen it, your instances should be there
  6. Sign in to your accounts, and configure Prism Launcher to your preferences

</details>

### TLauncher

_Not to be confused with [ATLauncher](#atlauncher)._

[TLauncher is malware](https://www.youtube.com/watch?v=SBTH9n6lz9o), so it will never be supported by Mindful Optimized.
It is highly recommended to [reset your entire computer](https://www.howtogeek.com/202590/stop-trying-to-clean-your-infected-computer-just-nuke-it-and-reinstall-windows/), then come back to this page and follow install instructions for any supported launcher.