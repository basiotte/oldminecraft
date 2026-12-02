# OldMinecraft — Minecraft 1.5.2 Preservation Archive

This repository preserves a complete, self-contained **Minecraft 1.5.2 `.minecraft` profile** together with installers for Windows, macOS, and Linux.

## Purpose

The main purpose of this project is to keep Minecraft 1.5.2 usable on older computers, especially legacy **32-bit PCs** and older operating systems that cannot reliably run modern launchers or modern Java environments. The project also preserves an important period of Minecraft history: the client, libraries, sounds, resources, configuration, launcher, and mod-ready structure are kept together so the game can be restored and studied in the future.

This launcher is written on top of the **MinecraftSP launcher created by AnjoCaido**. Full credit for the original launcher goes to AnjoCaido. This repository contains a preservation-oriented rebuild and compatibility modifications, but it does not claim authorship of the original MinecraftSP launcher.

This is a preservation archive, not a replacement for the official Minecraft service and not a claim of ownership over Mojang/Microsoft trademarks, game code, music, artwork, libraries, or other third-party material contained in the profile. Please respect the licenses, copyrights, and terms that apply to the original game and to every included component.

## What is included

The [`\.minecraft/`](./.minecraft/) directory is the complete preserved profile. It includes the Minecraft 1.5.2 game data, libraries, resources, configuration, launchers, and supporting files needed by the supplied installation.

The `launch/` directory contains:

- `MinecraftSP.exe` for Windows.
- `MinecraftSP.app.zip` for macOS.
- `MinecraftSP-linux` for Linux.
- `launch.jar`, the Java launcher archive.
- `launch.properties`, which contains launcher settings.
- `MinecraftSP.ico`, the Windows launcher icon.

The launcher classes use the Java 5 class-file format for compatibility with historical Java environments. The profile is intended for testing with an appropriate legacy Java runtime rather than assuming that the newest Java release will behave identically.

## Supported game JAR range

The launcher code was modified to accept multiple game `.jar` files in the same profile instead of depending on only one `minecraft.jar`. The historical range documented for this launcher goes from **Alpha v1.0** to **Beta 1.6.1**. `Beta 1.6.1` is the highest version confirmed in this preserved collection, and it is included as `.minecraft/bin/beta-1.6.1.jar`.

Historical launcher documentation places this launcher family in the Alpha v1.0 era and records that a new launcher generation appeared during the 1.6.1 snapshots. See [Versions missing from the launcher](https://minecraft.wiki/w/Versions_missing_from_the_launcher) and the historical [Beta 1.6.1](https://de.minecraft.wiki/w/Beta_1.6.1) page.

The selected game JARs are kept in `.minecraft/bin/`. This allows multiple versions to coexist in one preserved profile, provided that the selected JAR and its libraries belong to the same compatible version family.

## Protected dependencies and memory settings

The launcher was modified so that its dependencies remain inside the preserved profile instead of being presented as separate downloads in the interface. The libraries are kept primarily in `.minecraft/lib/` to protect the historical environment and reduce the chance of replacing a required dependency with an incompatible version. They are not omitted; they are stored with the archive as part of the preserved installation.

The launcher also allows the Java memory allocation to be configured in `.minecraft/launch.properties`:

```properties
xms=512
xmx=1024
```

`xms` is the initial JVM memory allocation and `xmx` is the maximum allocation, in megabytes, according to the way this launcher builds its Java arguments. Older 32-bit systems should use conservative values. Increase `xmx` only when the computer has enough physical memory and the game or installed mods actually require it.

## Forge Mod Loader for Minecraft 1.5.2

The preserved profile already contains the Forge/FML libraries used for Minecraft 1.5.2, including `forge-1.5.2.jar`, `forge-optifine-1.5.2.jar`, and the supporting libraries in `.minecraft/lib/`. The last public Forge build listed for Minecraft 1.5.2 is **7.8.1.738**, shown as both Latest and Recommended on the [official Forge 1.5.2 download page](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.5.2.html). The preserved Forge classes were compared with that build.

If you install another Forge version, replace the corresponding libraries in `.minecraft/lib/` and the selected Forge JARs in `.minecraft/bin/` consistently. Do not mix libraries from different Forge/FML builds: Forge, FML, Minecraft, OptiFine, and their dependencies must belong to the same target version. Make a backup of the profile before changing the preserved setup.

## Downloads

The packaged installers are published in the [MinecraftSP 1.5.2 Installers release](https://github.com/basiotte/oldminecraft/releases/tag/v1.0.0):

- `MinecraftSP-Windows-Installer.exe` — interactive Windows installer. It installs to `%APPDATA%\\.minecraft`, backs up an existing profile, and creates a MinecraftSP shortcut in the Start Menu.
- `MinecraftSP-macOS-Installer.pkg` — macOS Mavericks-and-newer installer. It installs the profile and extracts the application into `/Applications` instead of the Desktop.
- `MinecraftSP-Linux-Installer.run` — self-contained Linux installer with terminal confirmation and application-menu integration.

`README.txt` and `SHA256SUMS.txt` are included with the release for installation notes and checksum verification.

## Installation and backups

Each installer is self-contained. Before replacing an existing `.minecraft` directory, the installers attempt to preserve it as `.minecraft.bak`; if that name already exists, numbered backups such as `.minecraft.bak.1` are used.

The installers are interactive and show their destination before extraction. Do not interrupt the process while files are being copied. After installation, launch the platform-specific MinecraftSP entry from the installed profile or use the shortcut/application-menu entry created by the installer.

For manual restoration, copy this repository’s `.minecraft` directory to the location expected by the platform, preserving hidden files and the directory structure. Do not copy only the visible files: `launch/`, `lib/`, `bin/`, `resources/`, and the configuration files are part of the preserved profile.

## Preservation notes

For archival use, keep the repository release, the checksum file, and the complete `.minecraft` directory together. Verify downloaded files against `SHA256SUMS.txt` before extraction. It is also useful to keep an independent backup outside GitHub, because long-term preservation is strongest when multiple copies exist.

Future users may need an appropriate legacy Java runtime, compatibility settings, or an older operating system to reproduce the original behavior exactly. Modern systems may reject old executables, old Java security settings, or obsolete graphics/audio behavior even when the files themselves remain intact.

## Project goal

The goal of **OldMinecraft** is to keep a meaningful piece of Minecraft history available for the future and to make that preserved experience practical on old 32-bit computers. By preserving the complete profile instead of only a launcher or a few game binaries, this repository documents the surrounding ecosystem that made the Minecraft 1.5.2 experience work.
