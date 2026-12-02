OldMinecraft - Minecraft 1.5.2 Preservation Archive

This repository preserves a complete Minecraft 1.5.2 .minecraft profile and
self-contained installers for Windows, macOS, and Linux.

The main purpose is to keep Minecraft 1.5.2 usable on old computers,
especially legacy 32-bit PCs and older operating systems that cannot reliably
run modern Java environments. It also preserves an
important period of Minecraft history by keeping the client, resources,
libraries, launcher, and configuration together.

This launcher is written on top of the MinecraftSP launcher created by
AnjoCaido. Full credit for the original launcher goes to AnjoCaido. This
project contains preservation and compatibility modifications and does not
claim authorship of the original MinecraftSP launcher.

SUPPORTED JAR RANGE

The launcher was modified to accept multiple game .jar files in one profile.
The documented historical range is Alpha v1.0 through Beta 1.6.1. Beta 1.6.1
is the highest version confirmed in this preserved collection and is included
as .minecraft/bin/beta-1.6.1.jar.

MEMORY SETTINGS

Java memory can be changed directly in the launcher. When the values are
changed, the launcher saves them in .minecraft/launch.properties:

xms is the initial JVM memory and xmx is the maximum JVM memory, in megabytes.
Use conservative values on old 32-bit computers.

FORGE MOD LOADER 1.5.2

The profile includes Forge/FML libraries for Minecraft 1.5.2, including
forge-1.5.2.jar, forge-optifine-1.5.2.jar, and supporting libraries in
.minecraft/lib. The last public Forge build listed for Minecraft 1.5.2 is
7.8.1.738. If another Forge version is installed, replace the matching
libraries in .minecraft/lib consistently.
Do not mix dependencies from different Forge/FML builds. Back up the profile
before changing it.

SOURCES

AnjoCaido launcher source/archive:
https://github.com/Sinrel/AnjoCaido-Launcher

https://minecraft.wiki/w/Versions_missing_from_the_launcher
https://de.minecraft.wiki/w/Beta_1.6.1
https://files.minecraftforge.net/net/minecraftforge/forge/index_1.5.2.html

INSTALLERS

https://github.com/basiotte/oldminecraft/releases/tag/v1.0.0
