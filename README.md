# OldMinecraft — Minecraft 1.5.2 Preservation Archive

This repository preserves a complete, self-contained **Minecraft 1.5.2 `.minecraft` profile** together with installers for Windows, macOS, and Linux.

The purpose of this project is long-term preservation. Minecraft 1.5.2 is an important snapshot of the game’s early history: its client, libraries, sounds, resources, launcher, configuration, and mod-ready structure capture a distinct period of Minecraft that can otherwise become difficult to reproduce as operating systems, Java runtimes, download services, and old files disappear. This archive keeps the working game profile together in one place so that it can be studied, restored, and enjoyed in the future.

This is intended as a preservation archive, not as a replacement for the official Minecraft service or a claim of ownership over Mojang/Microsoft trademarks, game code, music, artwork, libraries, or other third-party material contained in the profile. The repository preserves the supplied profile as received and rebuilt for this project. Please respect the licenses, copyrights, and terms that apply to the original game and to every included third-party component.

## What is included

The [`\.minecraft/`](./.minecraft/) directory is the complete preserved profile. It includes the Minecraft 1.5.2 game data, libraries, resources, configuration, launcher files, platform launchers, and supporting files needed by the supplied installation.

The `launch/` directory contains the platform launchers:

- `MinecraftSP.exe` for Windows.
- `MinecraftSP.app.zip` for macOS.
- `MinecraftSP-linux` for Linux.
- `launch.jar`, the Java launcher archive.
- `launch.properties`, the launcher settings and login-persistence file.
- `MinecraftSP.ico`, the Windows launcher icon.

The launcher has been prepared for old systems and its Java class files use the Java 5 class-file format. The supplied profile is therefore intended for testing with the historical Java environment appropriate to Minecraft 1.5.2, rather than assuming that the newest Java release will behave identically.

## Downloads

The packaged installers are published in the [MinecraftSP 1.5.2 Installers release](https://github.com/basiotte/oldminecraft/releases/tag/v1.0.0):

- `MinecraftSP-Windows-Installer.exe` — interactive Windows installer. It installs to `%APPDATA%\\.minecraft`, creates a backup when an existing profile is present, and creates the MinecraftSP shortcut in the Start Menu.
- `MinecraftSP-macOS-Installer.pkg` — macOS Mavericks-and-newer installer. It installs the profile and extracts the application into `/Applications` instead of the Desktop.
- `MinecraftSP-Linux-Installer.run` — self-contained Linux installer with terminal confirmation and application-menu integration.

`README.txt` and `SHA256SUMS.txt` are included with the release for installation notes and checksum verification.

## Installation and backups

Each installer is self-contained. Before replacing an existing `.minecraft` directory, the installers attempt to preserve it as `.minecraft.bak`; if that name already exists, numbered backups such as `.minecraft.bak.1` are used.

The installers are interactive and show their destination before extraction. Do not interrupt the process while files are being copied. After installation, launch the platform-specific MinecraftSP entry from the installed profile or use the shortcut/application-menu entry created by the installer.

For manual restoration, copy this repository’s `.minecraft` directory to the location expected by the platform, preserving hidden files and the directory structure. Do not copy only the visible files: the `launch/`, `lib/`, `bin/`, `resources/`, and configuration files are part of the preserved profile.

## Login persistence

The launcher reads a non-empty username from `.minecraft/launch.properties` and saves the username when **Enter Game** is selected. The relevant keys are:

```properties
lastlogin=
lastlogin.username=
lastlogin.password=
```

The initial archive intentionally contains empty login values. No personal username or password is included. Java and the installed profile must have permission to write `launch.properties` for future login state to persist. The launcher also retains compatibility with the older `lastlogin` format used by historical versions.

## Preservation notes

For archival use, keep the repository release, the checksum file, and the complete `.minecraft` directory together. A future restoration should verify the downloaded files against `SHA256SUMS.txt` before extraction. It is also useful to retain a copy of the installer release and this README outside GitHub, because long-term preservation is strongest when there are multiple independent copies.

The profile is preserved as a historical software artifact. Future users may need an appropriate legacy Java runtime, compatibility settings, or an older operating system to reproduce the original behavior exactly. Modern systems may reject old executables, old Java security settings, or obsolete graphics/audio behavior even when the files themselves remain intact.

## Project goal

The goal of **OldMinecraft** is simple: keep a meaningful piece of Minecraft’s history available for the future. By preserving the complete profile instead of only a launcher or a few game binaries, this repository documents the surrounding ecosystem that made the 1.5.2 experience work. It gives future players, researchers, archivists, and developers a concrete starting point for understanding and restoring this era of the game.
