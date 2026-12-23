<div align="center">

<img src="assets/logo.png" width="112" height="112" alt="RustWind">

# RustWind

**by w3ritt**

**Your Windows, minus the bloat.**  
Native taskbar, File Explorer, instant file search, Task Manager, Settings, Disk analyzer and Windows utilities — rebuilt from scratch in Rust. Zero Electron, zero .NET, zero telemetry.

**English** · [Русский](README.ru.md) · [简体中文](README.zh.md) · [Español](README.es.md)

[![Release](https://img.shields.io/github/v/release/absolutso2new-collab/RustWind?style=flat-square&label=release&color=E05A2B)](https://github.com/absolutso2new-collab/RustWind/releases)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square)](https://github.com/absolutso2new-collab/RustWind/releases)
[![Made with Rust](https://img.shields.io/badge/made%20with-Rust-E05A2B?style=flat-square&logo=rust&logoColor=white)](https://github.com/absolutso2new-collab/RustWind)
[![Telemetry](https://img.shields.io/badge/telemetry-zero-111111?style=flat-square)](#whats-inside)

<br>

<img src="docs/screenshots/taskbar.webp" width="900" alt="RustWind desktop preview">

</div>

---

## Download

| File | Description |
|---|---|
| **[RustWind.exe](https://github.com/absolutso2new-collab/RustWind/releases/latest/download/RustWind.exe)** | Single self-contained installer & manager (Windows 10 / 11 x64) |

---

## What's Inside

- **Topbar (`topbar`)** — ultra-fast native taskbar/top bar with Liquid Glass & Windows themes, tray, live CPU/RAM widgets and app launcher.
- **RustWind Explorer (`rust-explorer`)** — native multi-threaded file manager with tabs, fast SSD copier, built-in ZIP/7z archive browsing, and desktop shell integration.
- **Instant Search (`rust-search`)** — MFT-based instant file & app search across all drives in milliseconds.
- **Task Manager (`rtaskmgr-win32`)** — lightweight Win32 process, CPU, GPU, memory and startup manager.
- **RustWind Settings (`rust-settings`)** — display, per-app audio, Wi-Fi/VPN/Bluetooth, Defender security, right-click menu cleaner, and built-in live video wallpapers.
- **Disk Analyzer (`wiztree`)** — instant treemap disk-usage scanner.
- **Photo Viewer (`photoview`)** — instant native image viewer.
- **WinTools (`wintools`)** — native Notepad, Calculator, Registry Editor, Event Viewer, Device Manager, Disk Management, and media player.
- **Shortcuts (`rust-shortcuts`)** — unified global hotkey manager with conflict detection.
- **Debloat & Purge (`debloat` / `purge`)** — reversible telemetry/bloatware disabler and CLI junk remover.

---

## Installation & Quick Start

1. Download **`RustWind.exe`** from the [latest release](https://github.com/absolutso2new-collab/RustWind/releases/latest).
2. Run **`RustWind.exe`** as Administrator.
3. Choose a preset or pick individual components in **Choose yourself** (you can install only standalone tools like Explorer, Disk Analyzer, or Photo Viewer without touching the Windows taskbar).
4. Click **Install** — every reversible system change is backed up automatically and restored cleanly on uninstall.

### Build from Source

```powershell
git clone https://github.com/absolutso2new-collab/RustWind.git
cd RustWind
powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1
```

The self-contained binary is written to `target\release\plugin-launcher.exe` (rename to `RustWind.exe`).

---

## License

MIT OR Apache-2.0. Created and maintained by **w3ritt**.
