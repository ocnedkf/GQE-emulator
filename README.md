<!-- markdownlint-disable -->
<!-- cspell:disable -->

[![中文](https://img.shields.io/badge/lang-中文-red.svg)](https://github.com/ocnedkf/GQE-emulator/blob/v0.4-beta/README-zh_CN.md)
[![English](https://img.shields.io/badge/lang-English-blue.svg)](README.md)

> [!NOTE]
> You are currently in the v0.4-beta channel

> [!WARNING]
> This emulator is still in the beta stage, so there may be several bugs that have not yet been discovered. We apologize for any inconvenience this may cause and appreciate your understanding

# GQE-emulator

GQE is an emulator that runs Windows x86_64 programs on Android ARM64 devices, no root, relying on [Termux](https://github.com/termux/termux-app), [Termux-X11](https://github.com/termux/termux-x11), and [InputBridge](https://inputbridge.net/)
<br>

![Alt text](doc/Tools.jpg)
<br>
<br>
Have an improvement? Please submit a pull request — we accept constructive contributions.

# Installation

Execute the following command in Termux (ensure that the 64-bit version is used)
<br>

```bash
curl -s -o g https://raw.githubusercontent.com/ocnedkf/GQE-emulator/refs/heads/v0.4-beta/install-sh && chmod +x g && ./g
```

# Launch the GQE

Execute the following command

```bash
start-gqe
```

> [!IMPORTANT]
> Please ensure that sufficient RAM is available during use to prevent Termux from being terminated in the background

# Terminate GQE

Close all windows or run the command below

```bash
kill-gqe
```

# GQE Settings

**To open the settings menu, run `start-gqe -s` or `start-gqe --settings`.**

The menu provides the following options:

- **Display:** Choose a preset resolution or enter a custom resolution in `WIDTHxHEIGHT` format. You can also enter a DPI value. If the resolution is missing or invalid, GQE falls back to `1024x768`; invalid DPI values are ignored.
- **Audio:** Enter and save an audio latency value in milliseconds.
- **Wine:** Configure DLL overrides or view Wine information.
- **Drive letters:** Add, remove, or view drive-letter mappings.
- **More settings:** Save a time zone ID, edit configuration files, select a WineD3D or VirGL graphics backend, and set a custom BMP wallpaper.

# GQE Configuration

> [!Tip]
> In the Start Menu, you can adjust the application's Mesa and D3D files via the 'Install' and 'Programs' options, as well as quickly configure settings using winecfg, among other functions.

You can find the configuration files at the path `/storage/emulated/0/.gqe-start`.

| File Name        | Description                                 |
| ---------------- | ------------------------------------------- |
| `all_var.txt`    | GQE global environment variables            |
| `dxvk_settings`  | DXVK configuration file                     |
| `mesa_var.txt`   | Mesa Gallium driver selection               |
| `mesa_var_v.txt` | Mesa Vulkan driver selection                |
| `mesa_var_f.txt` | Points to the Vulkan ICD‑JSON manifest file |
| `log.txt`        | Wine runtime log file                       |

# Fix GQE

Try `start-gqe -f` to repair the Wine prefix or reinitialize it

> [!Tip]
> If you only want to perform reinitialization, delete the Wine prefix before executing the command
> 
> The directory path is `$HOME/.gqe-data-v0.4/.wine`

# Uninstallation

Execute the following command
<br>
Warning: This will delete GQE along with all data stored within it
<br>
Do not attempt to execute without GQE installation!!!
<br>

```bash
curl -s -o u https://raw.githubusercontent.com/ocnedkf/GQE-emulator/refs/heads/v0.4-beta/uninstall-gqe && chmod +x u && ./u
```

# Device Requirements

An Android ARM64 device with Android version 8 or above, requiring at least approximately 5.5GB of space

# Third party applications

- [7-Zip](https://7-zip.org/) - GNU LGPL v2.1 or later; 7z.dll also contains BSD-2-Clause/BSD-3-Clause components and an unRAR license restriction.

- [Box64 (Custom)](https://github.com/Pipetto-crypto/box64) - MIT License

- [D7VK](https://github.com/WinterSnowfall/d7vk) - zlib License

- [D8VK](https://github.com/AlpyneDreams/d8vk) - zlib License

- [DXVK](https://github.com/doitsujin/dxvk) - zlib License

- [DXVK-ASYNC](https://github.com/Sporif/dxvk-async)

- [DXVK-GPLASYNC](https://gitlab.com/Ph42oN/dxvk-gplasync)

- [InputBridge](https://inputbridge.net/)

- [Mesa](https://gitlab.freedesktop.org/mesa/mesa/) - MIT for most code; component and file licenses vary.

- [Mesa-Turnip-25.1.0-Devel (Custom)](https://github.com/K11MCH1/WinlatorTurnipDrivers)
  
- [Mesa-Turnip-26.3.0-Devel](https://github.com/ocnedkf/Turnip-Build)

- [Mesa-VirGL (Custom)](https://github.com/alexvorxx/Mesa-VirGL)

- [Proton-Wine (Custom)](https://github.com/ocnedkf/proton-wine-custom) - GNU LGPL v2.1 or later

- [Termux-APP](https://github.com/termux/termux-app) - GPL-3.0-only (with stated exceptions for bundled libraries)

- [Termux-Glibc-Packages](https://github.com/termux-pacman/glibc-packages) - MIT License

- [Termux-Packages](https://github.com/termux/termux-packages) - Apache License 2.0 for build infrastructure; package scripts and patches follow each package's license.

- [Termux-X11](https://github.com/termux/termux-x11) - GPL-3.0

- [Tiny File Manager](https://github.com/radzikpwnz/tfm) - MIT License

- [Ubuntu-Packages](https://packages.ubuntu.com/noble/) 

- [VKD3D](https://github.com/HansKristian-Work/vkd3d-proton) - GNU LGPL v2.1 or later

- [Wine (Custom)](https://github.com/ocnedkf/wine-custom) - GNU LGPL v2.1 or later

- [Wine-Gecko](https://gitlab.winehq.org/wine/wine-gecko) - MPL-2.0 for most code, plus LGPL, GPL, and other third-party licenses.

- [Wine-Mono](https://gitlab.winehq.org/mono/wine-mono) - Multiple licenses, including MIT/X11, LGPL, GPL with exceptions, BSD, zlib, and MS-PL

- [WineD3D](https://gitlab.winehq.org/wine/wine/-/tree/master/dlls/wined3d) **Precompiled From** [Federico Dossena](https://fdossena.com/?p=wined3d/index.frag) - GNU LGPL v2.1 or later
