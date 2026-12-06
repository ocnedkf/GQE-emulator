<!-- markdownlint-disable -->
<!-- cspell:disable -->

> [!NOTE]
> 当前为 v0.4-beta 频道

> [!WARNING]
> 本模拟器尚处于测试阶段，不排除存在未知问题。对此造成的不便敬请谅解

# GQE-模拟器

GQE是一个在Android ARM64设备上运行windows x86_64程序的模拟器，无需root，依赖[Termux](https://github.com/termux/termux-app)，[Termux-X11](https://github.com/termux/termux-x11)，和[InputBridge](https://inputbridge.net/)
<br>
![Alt text](doc/Tools.jpg)
<br>
<br>
有改进想法？请提交拉取请求 — 我们接受建设性贡献

# 安装

在Termux中执行以下命令
<br>

```bash
curl -s -o g https://gh-proxy.org/https://raw.githubusercontent.com/ocnedkf/GQE-emulator/refs/heads/v0.4-beta/zh_CN/install-sh && chmod +x g && ./g
```

# 启动 GQE

执行以下命令

```bash
start-gqe
```

> [!IMPORTANT]
> 使用时请确保留有充足的运行内存，防止Termux被杀后台

# 终止 GQE

关闭所有窗口或执行以下命令

```bash
kill-gqe
```

# GQE 设置

**若要进入设置菜单，请执行 `start-gqe -s` 或 `start-gqe --settings`**

设置菜单提供以下选项：

- **显示设置：** 选择预设分辨率，或按照 `宽度x高度` 格式输入自定义分辨率；也可以设置 DPI。分辨率缺失或无效时，GQE 会回退至 `1024x768`；无效的 DPI 值将被忽略。
- **音频设置：** 输入并保存以毫秒为单位的音频延迟值。
- **Wine 设置：** 配置 DLL 覆盖或查看 Wine 信息。
- **盘符设置：** 添加、删除或查看盘符映射。
- **更多设置：** 保存时区 ID、编辑配置文件、选择 WineD3D 或 VirGL 图形后端，以及设置 BMP 格式的自定义壁纸。

# 配置 GQE

> [!Tip]
> 你可在开始菜单中，通过“安装”和“Programs”选项，调整应用的Mesa与D3D文件，并使用 winecfg 快捷调整配置，等等

你可以在`/storage/emulated/0/.gqe-start`路径下找到配置文件

| 文件名              | 作用说明                       |
| ---------------- | -------------------------         |
| `all_var.txt`    | GQE 全局环境变量                   |
| `dxvk_settings.ini` | DXVK 配置文件                   |
| `mesa_var.txt`   | Mesa Gallium 驱动选择             |
| `mesa_var_v.txt` | Mesa Vulkan 驱动选择              |
| `mesa_var_f.txt` | 指向 Vulkan ICD‑JSON 文本清单文件  |
| `log.txt`        | Wine 运行时日志文件               |

# 修复 GQE

执行 `start-gqe -f`以修复前缀或重新初始化

> [!Tip]
> 若只想重新初始化，在执行命令前删除前缀文件即可
> 
> 前缀文件目录在 `$HOME/.gqe-data-v0.4/.wine`

# 卸载

执行以下命令
<br>
警告：这会删除GQE及其内的所有数据
<br>
不要在未安装GQE的情况下尝试执行！！！
<br>

```bash
curl -s -o u https://gh-proxy.org/https://raw.githubusercontent.com/ocnedkf/GQE-emulator/refs/heads/v0.4-beta/zh_CN/uninstall-gqe && chmod +x u && ./u
```

# 设备要求

一台Android版本大于等于8的ARM64设备，并确保剩余至少5.5GB的存储空间

# 第三方应用程序

- [7-Zip](https://7-zip.org/) - GNU LGPL v2.1 或更高版本；7z.dll 还包含采用 BSD-2-Clause/BSD-3-Clause 许可证的组件，并受 unRAR 许可证限制。

- [Box64（自定义）](https://github.com/Pipetto-crypto/box64) - MIT 许可证

- [D7VK](https://github.com/WinterSnowfall/d7vk) - zlib 许可证

- [D8VK](https://github.com/AlpyneDreams/d8vk) - zlib 许可证

- [DXVK](https://github.com/doitsujin/dxvk) - zlib 许可证

- [DXVK-ASYNC](https://github.com/Sporif/dxvk-async)

- [DXVK-GPLASYNC](https://gitlab.com/Ph42oN/dxvk-gplasync)

- [InputBridge](https://inputbridge.net/)

- [Mesa](https://gitlab.freedesktop.org/mesa/mesa/) - 大部分代码采用 MIT 许可证；不同组件和文件的许可证可能有所不同。

- [Mesa-Turnip-25.1.0-Devel (自定义)](https://github.com/K11MCH1/WinlatorTurnipDrivers)
- 
- [Mesa-Turnip-26.3.0-Devel](https://github.com/ocnedkf/Turnip-Build)

- [Mesa-VirGL（自定义）](https://github.com/alexvorxx/Mesa-VirGL)

- [Proton-Wine（自定义）](https://github.com/ocnedkf/proton-wine-custom) - GNU LGPL v2.1 或更高版本

- [Termux-APP](https://github.com/termux/termux-app) - GPL-3.0-only 许可证（附带库有声明的例外）

- [Termux-Glibc-Packages](https://github.com/termux-pacman/glibc-packages) - MIT 许可证

- [Termux-Packages](https://github.com/termux/termux-packages) - 构建基础设施采用 Apache License 2.0；各软件包的脚本和补丁遵循对应软件包的许可证。

- [Termux-X11](https://github.com/termux/termux-x11) - GPL-3.0 许可证

- [Tiny File Manager](https://github.com/radzikpwnz/tfm) - MIT 许可证

- [Ubuntu-Packages](https://packages.ubuntu.com/noble/)

- [VKD3D](https://github.com/HansKristian-Work/vkd3d-proton) - GNU LGPL v2.1 或更高版本

- [Wine（自定义）](https://github.com/ocnedkf/wine-custom) - GNU LGPL v2.1 或更高版本

- [Wine-Gecko](https://gitlab.winehq.org/wine/wine-gecko) - 大部分代码采用 MPL-2.0 许可证，另包含 LGPL、GPL 及其他第三方许可证。

- [Wine-Mono](https://gitlab.winehq.org/mono/wine-mono) - 使用多种许可证，包括 MIT/X11、LGPL、附带例外条款的 GPL、BSD、zlib 和 MS-PL。

- [WineD3D](https://gitlab.winehq.org/wine/wine/-/tree/master/dlls/wined3d) **预编译版本来源：** [Federico Dossena](https://fdossena.com/?p=wined3d/index.frag) - GNU LGPL v2.1 或更高版本
