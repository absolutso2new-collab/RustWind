<div align="center">

<img src="assets/logo.png" width="112" height="112" alt="RustWind">

# RustWind

**by w3ritt**

**Tu Windows, sin bloatware.**  
Barra de tareas nativa, Explorador de archivos, búsqueda instantánea, Administrador de tareas, Configuración y utilidades — reconstruidos en Rust. Sin Electron, sin .NET y con cero telemetría.

[English](README.md) · [Русский](README.ru.md) · [简体中文](README.zh.md) · **Español**

[![Release](https://img.shields.io/github/v/release/absolutso2new-collab/RustWind?style=flat-square&label=versión&color=E05A2B)](https://github.com/absolutso2new-collab/RustWind/releases)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square)](https://github.com/absolutso2new-collab/RustWind/releases)
[![Made with Rust](https://img.shields.io/badge/made%20with-Rust-E05A2B?style=flat-square&logo=rust&logoColor=white)](https://github.com/absolutso2new-collab/RustWind)
[![Telemetry](https://img.shields.io/badge/telemetría-cero-111111?style=flat-square)](#qué-incluye)

<br>

<img src="docs/screenshots/taskbar.webp" width="900" alt="Vista previa de RustWind">

</div>

---

## Descargar

| Archivo | Descripción |
|---|---|
| **[RustWind.exe](https://github.com/absolutso2new-collab/RustWind/releases/latest/download/RustWind.exe)** | Instalador y gestor autónomo en un solo ejecutable (Windows 10 / 11 x64) |

---

## Qué incluye

- **Barra nativa (`topbar`)** — barra ultrarrápida con estilos Liquid Glass y Windows, bandeja del sistema y widgets de CPU/RAM.
- **Explorador (`rust-explorer`)** — gestor de archivos con pestañas, copia rápida para SSD y exploración nativa de archivos ZIP/7z.
- **Búsqueda instantánea (`rust-search`)** — búsqueda MFT en milisegundos en todas las unidades.
- **Administrador de tareas (`rtaskmgr-win32`)** — monitor ligero de procesos, CPU, GPU, memoria e inicio.
- **Configuración (`rust-settings`)** — pantalla, audio por aplicación, Wi-Fi/VPN/Bluetooth, menú contextual y fondos de video animados.
- **Analizador de disco (`wiztree`)** — mapa visual instantáneo del espacio en disco.
- **Visor de fotos (`photoview`)** — visor nativo ultrarrápido.
- **WinTools (`wintools`)** — Bloc de notas, Calculadora, Editor del Registro, Visor de eventos, Administrador de dispositivos y reproductor multimedia.
- **Atajos (`rust-shortcuts`)** — gestor unificado de atajos globales.
- **Limpieza (`debloat` / `purge`)** — desactivación reversible de telemetría y eliminación de bloatware.

---

## Instalación y primeros pasos

1. Descarga **`RustWind.exe`** desde [Releases](https://github.com/absolutso2new-collab/RustWind/releases/latest).
2. Ejecuta **`RustWind.exe`** como Administrador.
3. Elige un perfil o selecciona manualmente los componentes que desees.
4. Pulsa **Instalar** — los cambios reversibles se respaldan automáticamente y se restauran al desinstalar.

### Compilar desde el código fuente

```powershell
git clone https://github.com/absolutso2new-collab/RustWind.git
cd RustWind
powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1
```

---

## Licencia

MIT OR Apache-2.0. Creado y mantenido por **w3ritt**.
