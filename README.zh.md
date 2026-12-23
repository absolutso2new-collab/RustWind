<div align="center">

<img src="assets/logo.png" width="112" height="112" alt="RustWind">

# RustWind

**by w3ritt**

**告别臃肿的 Windows。**  
用 Rust 从零重构的原生任务栏、文件资源管理器、极速文件搜索、任务管理器、系统设置与实用工具套件。无 Electron、无 .NET、零遥测。

[English](README.md) · [Русский](README.ru.md) · **简体中文** · [Español](README.es.md)

[![Release](https://img.shields.io/github/v/release/absolutso2new-collab/RustWind?style=flat-square&label=版本&color=E05A2B)](https://github.com/absolutso2new-collab/RustWind/releases)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square)](https://github.com/absolutso2new-collab/RustWind/releases)
[![Made with Rust](https://img.shields.io/badge/made%20with-Rust-E05A2B?style=flat-square&logo=rust&logoColor=white)](https://github.com/absolutso2new-collab/RustWind)
[![Telemetry](https://img.shields.io/badge/遥测-0%25-111111?style=flat-square)](#内置组件)

<br>

<img src="docs/screenshots/taskbar.webp" width="900" alt="RustWind 桌面预览">

</div>

---

## 下载

| 文件 | 说明 |
|---|---|
| **[RustWind.exe](https://github.com/absolutso2new-collab/RustWind/releases/latest/download/RustWind.exe)** | 单文件独立安装与组件管理器 (Windows 10 / 11 x64) |

---

## 内置组件

- **顶栏/任务栏 (`topbar`)** — 极速原生任务栏，支持 Liquid Glass 与经典样式、系统托盘和实时 CPU/内存组件。
- **文件管理器 (`rust-explorer`)** — 多标签页原生资源管理器，支持 SSD 多线程复制、直接浏览 ZIP/7z 压缩包。
- **毫秒级搜索 (`rust-search`)** — 基于 MFT 的全盘文件与应用瞬时搜索。
- **任务管理器 (`rtaskmgr-win32`)** — 轻量级原生进程、CPU、GPU、内存和启动项管理器。
- **系统设置 (`rust-settings`)** — 显示器、应用独立音量、Wi-Fi/VPN/蓝牙、右键菜单清理与内置动态视频壁纸。
- **磁盘空间分析 (`wiztree`)** — 瞬时扫描并可视化磁盘占用。
- **图片查看器 (`photoview`)** — 极速原生看图工具。
- **系统工具集 (`wintools`)** — 原生记事本、计算器、注册表、事件查看器、设备管理器、磁盘管理与播放器。
- **快捷键管理 (`rust-shortcuts`)** — 统一全局快捷键设置与冲突检测。
- **精简优化 (`debloat` / `purge`)** — 可逆的系统遥测关闭与预装冗余应用清理。

---

## 安装与快速上手

1. 从 [Releases](https://github.com/absolutso2new-collab/RustWind/releases/latest) 下载 **`RustWind.exe`**。
2. 以管理员身份运行 **`RustWind.exe`**。
3. 选择预设方案，或在 **自定义选择** 中仅勾选你需要的独立工具。
4. 点击 **安装** —— 所有可逆系统修改均会自动备份，卸载时完整还原。

### 从源码编译

```powershell
git clone https://github.com/absolutso2new-collab/RustWind.git
cd RustWind
powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1
```

---

## 许可证

MIT OR Apache-2.0。由 **w3ritt** 开发与维护。
