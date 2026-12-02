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

The initial archive intentionally contains empty login values. No personal username or password is included. Java and the installed profile must have permission to write `launch.properties` for future login state to persist. The launcher also retains compatibility with the older `lastlogin` format used by historical versions.

## Preservation notes

For archival use, keep the repository release, the checksum file, and the complete `.minecraft` directory together. A future restoration should verify the downloaded files against `SHA256SUMS.txt` before extraction. It is also useful to retain a copy of the installer release and this README outside GitHub, because long-term preservation is strongest when there are multiple independent copies.

The profile is preserved as a historical software artifact. Future users may need an appropriate legacy Java runtime, compatibility settings, or an older operating system to reproduce the original behavior exactly. Modern systems may reject old executables, old Java security settings, or obsolete graphics/audio behavior even when the files themselves remain intact.

## Project goal

The goal of **OldMinecraft** is simple: keep a meaningful piece of Minecraft’s history available for the future. By preserving the complete profile instead of only a launcher or a few game binaries, this repository documents the surrounding ecosystem that made the 1.5.2 experience work. It gives future players, researchers, archivists, and developers a concrete starting point for understanding and restoring this era of the game.

## Nota técnica sobre o launcher preservado

O código Java deste launcher foi modificado para aceitar vários arquivos `.jar` de jogo dentro do mesmo perfil, em vez de depender de um único `minecraft.jar`. Nesta preservação, a faixa documentada vai do **Alpha v1.0** — a família histórica desse launcher começou durante o desenvolvimento do Alpha v1.0 — até a **Beta 1.6.1**, que é a última versão confirmada nesta coleção para esse launcher. A `Beta 1.6.1` está presente em `.minecraft/bin/beta-1.6.1.jar`. A própria documentação histórica registra que a mudança para uma nova geração de launcher ocorreu durante os snapshots de 1.6.1. Consulte [Versions missing from the launcher](https://minecraft.wiki/w/Versions_missing_from_the_launcher) e a página histórica da [Beta 1.6.1](https://de.minecraft.wiki/w/Beta_1.6.1).

A seleção do JAR é feita pelo launcher e pelos nomes mantidos em `.minecraft/bin/`. Por isso, as dependências não aparecem como uma lista de downloads na interface: elas são mantidas no próprio perfil, na pasta `lib/`, para proteger a reprodução do ambiente histórico e evitar que bibliotecas externas sejam trocadas ou baixadas em versões incompatíveis. O objetivo é preservar o conjunto de dependências junto com o jogo, não esconder arquivos do usuário.

O launcher também permite configurar quanta memória a JVM poderá utilizar. Os valores ficam em `.minecraft/launch.properties`:

```properties
xms=512
xmx=1024
```

`xms` define a memória inicial e `xmx` define o limite máximo, em megabytes, conforme a forma como o launcher monta os argumentos da JVM. Em máquinas antigas, use valores modestos; em máquinas modernas, aumente `xmx` somente se houver memória física suficiente e se o jogo ou os mods realmente precisarem dela.

### Forge Mod Loader para Minecraft 1.5.2

O perfil já contém as bibliotecas do Forge/FML para Minecraft 1.5.2 usadas por esta preservação, incluindo os arquivos `forge-1.5.2.jar` e `forge-optifine-1.5.2.jar`, além das bibliotecas auxiliares em `lib/`. A última build pública listada pelo site oficial do Forge para Minecraft 1.5.2 é a **7.8.1.738**, indicada como Latest e Recommended na [página oficial de downloads do Forge 1.5.2](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.5.2.html); o conteúdo das classes Forge preservadas foi conferido contra essa build.

Se você instalar outra versão do Forge, será necessário substituir de forma consistente as bibliotecas correspondentes na pasta `.minecraft/lib/` e os JARs Forge selecionados em `.minecraft/bin/`. Não misture bibliotecas de builds diferentes: Forge, FML, Minecraft, OptiFine e suas dependências precisam pertencer à mesma versão-alvo. Faça uma cópia de segurança do perfil antes da troca para manter o estado preservado deste repositório.
