![Prism Launcher Multi-Instance Manager](assets/banner.png)

![License](https://img.shields.io/badge/license-GPL--3.0-blue)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6)
![Language](https://img.shields.io/badge/language-C%2B%2B20-00599C)

**Prism Launcher is an open-source Minecraft launcher for Windows that lets you install, organize, and run multiple Minecraft instances independently.** Manage different game versions, mod loaders, mods, and Java configurations without maintaining separate launcher installations.

## Installation

**Download the Windows application**

1. Open the repository's [Releases](../../releases) page.
2. Download the latest release archive **`Prism Launcher Multi-Instance Manager 4.1.2.zip`**.
3. Extract the archive into a folder of your choice.
4. Keep **`Prism Launcher Multi-Instance Manager 4.1.2.exe`** and `libvlc.dll` together in that folder.
5. Double-click **`Prism Launcher Multi-Instance Manager 4.1.2.exe`** to launch the application.

## Features

- **Multiple Minecraft Instances:** Create separate game installations with their own settings, saves, resource packs, and mods.
- **Independent Configurations:** Configure each instance without changing the settings of other installations.
- **Mod Loader Support:** Manage modded Minecraft environments using Fabric, Forge, and Quilt.
- **Modrinth Integration:** Access the Modrinth mod ecosystem when managing compatible Minecraft instances.
- **Java Configuration:** Set Java-related options for individual game installations.
- **Modpack Management:** Organize separate modpack installations and keep their files isolated.
- **Version Management:** Maintain different Minecraft versions and configurations side by side.

## Overview

![Features](assets/features.png)

Prism Launcher uses an instance-based approach to Minecraft installation management. Instead of treating the game as one shared installation, each instance has its own directory and configuration.

This makes it practical to maintain separate environments for vanilla Minecraft, modded gameplay, testing, and different modpack configurations.

The launcher is built with C++20 and Qt. Its interface provides access to instance management and the settings needed to configure individual game installations.

## Usage

1. **Start Prism Launcher:** Open the Windows application after installation.
2. **Configure the launcher:** Set up your Minecraft account and review the available Java configuration options.
3. **Create an instance:** Select the Minecraft version you want to install and create a separate game environment.
4. **Configure mod loaders:** Choose a compatible loader such as Fabric, Forge, or Quilt when setting up a modded instance.
5. **Manage your installation:** Add compatible mods, adjust instance settings, and organize your game files.
6. **Launch Minecraft:** Select an instance and start the game using its saved configuration.

## Minecraft Mod Loaders and Instances

Each instance maintains its own game environment, making it easier to switch between different Minecraft setups.

Common uses include:

- Keeping vanilla and modded Minecraft installations separate.
- Testing different Minecraft versions.
- Maintaining independent Fabric, Forge, and Quilt environments.
- Organizing different modpacks without mixing their files.
- Running separate configurations for different gameplay requirements.

## Security

Prism Launcher manages local Minecraft instance files and communicates with relevant online services for account authentication, game downloads, and supported mod distribution features. Network access may be required for these operations.

Only download application builds and updates from sources you trust. Review the permissions and contents of third-party mods and modpacks before installing them.

If you encounter a security issue or unexpected application behavior, report it through the project's GitHub issue tracker with relevant details.

## License

GNU General Public License v3.0 (GPL-3.0).
