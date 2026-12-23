<div align="center">

<img src="assets/logo.png" width="112" height="112" alt="RustWind">

# RustWind

**by w3ritt**

**Твоя Windows без лишнего мусора.**  
Нативная панель задач, Проводник, мгновенный поиск файлов, Диспетчер задач, Настройки, анализ диска и системные утилиты — переписаны с нуля на Rust. Ноль Electron, ноль .NET, ноль телеметрии.

[English](README.md) · **Русский** · [简体中文](README.zh.md) · [Español](README.es.md)

[![Release](https://img.shields.io/github/v/release/absolutso2new-collab/RustWind?style=flat-square&label=релиз&color=E05A2B)](https://github.com/absolutso2new-collab/RustWind/releases)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square)](https://github.com/absolutso2new-collab/RustWind/releases)
[![Made with Rust](https://img.shields.io/badge/made%20with-Rust-E05A2B?style=flat-square&logo=rust&logoColor=white)](https://github.com/absolutso2new-collab/RustWind)
[![Telemetry](https://img.shields.io/badge/телеметрия-0%25-111111?style=flat-square)](#что-внутри)

<br>

<img src="docs/screenshots/taskbar.webp" width="900" alt="Превью RustWind">

</div>

---

## Скачать

| Файл | Описание |
|---|---|
| **[RustWind.exe](https://github.com/absolutso2new-collab/RustWind/releases/latest/download/RustWind.exe)** | Один самодостаточный установщик и менеджер компонентов (Windows 10 / 11 x64) |

---

## Что внутри

- **Панель задач (`topbar`)** — сверхбыстрая нативная панель с темами Liquid Glass и Windows, треем, виджетами CPU/RAM и лаунчером приложений.
- **Проводник (`rust-explorer`)** — быстрый файловый менеджер с вкладками, многопоточным копированием на SSD, просмотром ZIP/7z как папок и интеграцией с рабочим столом.
- **Мгновенный поиск (`rust-search`)** — поиск файлов и программ по MFT за миллисекунды по всем дискам.
- **Диспетчер задач (`rtaskmgr-win32`)** — лёгкий нативный менеджер процессов, CPU, GPU, памяти и автозагрузки.
- **Настройки (`rust-settings`)** — дисплей, громкость по приложениям, Wi-Fi/VPN/Bluetooth, защита Windows, очистка контекстного меню и встроенные живые видеообои.
- **Анализатор диска (`wiztree`)** — мгновенная визуальная карта занятого места на диске.
- **Просмотр фото (`photoview`)** — моментальный просмотрщик изображений.
- **Утилиты (`wintools`)** — нативные Блокнот, Калькулятор, Редактор реестра, Просмотр событий, Диспетчер устройств, Управление дисками и медиаплеер.
- **Горячие клавиши (`rust-shortcuts`)** — единый менеджер хоткеев с проверкой конфликтов.
- **Очистка (`debloat` / `purge`)** — обратимое отключение телеметрии Windows и CLI-удаление предустановленного мусора.

---

## Установка и первый запуск

1. Скачай **`RustWind.exe`** из раздела [Releases](https://github.com/absolutso2new-collab/RustWind/releases/latest).
2. Запусти **`RustWind.exe`** от имени администратора.
3. Выбери готовый пресет или отметь нужные компоненты вручную в **Выбрать самому** (можно поставить только отдельные утилиты вроде Проводника или анализатора диска, не меняя панель задач).
4. Нажми **Установить** — все обратимые изменения системы автоматически сохраняются в резервную копию и откатываются при удалении.

### Сборка из исходников

```powershell
git clone https://github.com/absolutso2new-collab/RustWind.git
cd RustWind
powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1
```

Готовый файл появится в `target\release\plugin-launcher.exe` (переименуй в `RustWind.exe`).

---

## Лицензия

MIT OR Apache-2.0. Автор и разработчик — **w3ritt**.
