## 8. AROMA-Next-Filemanager & Root Module Manager

Built directly into the shared AROMA-Next binary (`src/main/aroma_filemanager.c`), with zero duplicate code.

### 3 Ways to Launch It
1. **From any AROMA-Next installer:** Tap the **3-Dot Menu → `Filemanager`** at any screen (returns straight back to your wizard step without losing selections!).
2. **Standalone ZIP:** Flash **`AROMA-Next-Filemanager.zip`** directly in Recovery.
3. **From `aroma-config`:** Call `filemanager();` or `filemanager("/data/adb/modules");`.

### The 4 Unified Top Tabs

| Tab | Default Path | Capabilities |
| :--- | :--- | :--- |
| **`Modules`** | `/data/adb/modules` | Lists all Magisk, KernelSU, and APatch modules with `module.prop` metadata and live status badges (`ACTIVE`, `DISABLED`, `REMOVE PENDING`, `UPDATE PENDING`). One-tap **Enable / Disable** (`disable` flag), **Mark for Removal on Reboot** (`remove` flag), **Delete Module Now**, **Browse Module Files**, **Edit `module.prop`**, and **Edit `system.prop`**. |
| **`Storage`** | `/sdcard` (`/data/media/0`) | Full file browser with recursive **Copy**, **Cut / Move**, **Paste**, **Delete**, **Rename**, **New Folder**, **New Text File**, **`chmod`** (presets & custom octal), **Properties**, hidden `.dotfiles` toggle, plus built-in **ZIP Inspector & Extractor** (tap any `.zip` → *Inspect ZIP Contents* or *Extract ZIP Here*). |
| **`System`** | `/` & mountpoints | Quick navigation across `/`, `/system`, `/system_root`, `/vendor`, `/product`, `/system_ext`, `/odm`, `/data`, `/cache`, `/persist`, `/metadata`, `/tmp` with live `/proc/mounts` **`[RW]` / `[RO]`** + filesystem badges, active A/B Slot readout, and a **`Remount Partition RW`** helper. |
| **`Tools`** | Recovery Rescue Toolkit | **Bootloop-Saver (1-Tap Disable ALL / Re-Enable ALL Modules)**, **Log Viewer & Exporter** (`/tmp/recovery.log`, live `dmesg`, `/sys/fs/pstore/console-ramoops*` with red/amber ERROR/WARN highlighting + export to `/sdcard/ANI/Logs/`), **Partition / Slot Info Card & 1-Tap Raw Boot Backup** (dumps active-slot `boot`, `init_boot`, `dtbo` to `/sdcard/ANI/Backups/`), **Network / USB-C LAN Status Probe**, **Quick Reboot Menu** (*System, Recovery, Bootloader, Fastbootd*), **Backup `/tmp/recovery.log`**, **Export Hardware Diagnostic Report** (`/sdcard/AROMA-Next-Diagnostics.txt`), hidden files toggle, remount RW, and Go to Path. |

### Built-In Touch Keyboard & Text Line Editor
- Full on-screen **QWERTY keyboard** with lowercase, uppercase, numbers/symbols, and UTF-8 backspace.
- Built-in **Text Viewer & Line Editor** supporting files up to **256 KB / 4,096 lines** with automatic binary-file protection so you never corrupt compiled ELF/DEX/APK files.

---

---

← [[7. Custom ROMs, Kernels & AnyKernel3|Custom-ROMs-Kernels-and-AnyKernel3]]  |  [[Home]]  |  [[9. Themes, Accents, Sounds & Rotation|Themes-Accents-Sounds-and-Rotation]] →
