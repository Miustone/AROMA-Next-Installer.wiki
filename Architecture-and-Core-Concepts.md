## 1. Architecture & Core Concepts

**AROMA-Next-Installer** revives Ahmad Amarullah's classic AROMA Installer for modern Android devices while solving every architectural barrier introduced since Android 10:

- **Pure Static Native Binaries (`arm64-v8a` + `armeabi-v7a`):** Zero shared-library dependencies (`libdrm.so`, `libasound.so`, `libc++`, etc. are not required). Built with Android NDK r27c or `zig cc` (`aarch64-linux-musl` / `arm-linux-musleabihf`), vendoring **`zlib 1.4`**, **`libpng 1.6.59`** (ARM NEON), **`FreeType 2.15.0`**, and RFC 3629 **`minutf8`**.
- **Dual Display Engine (`DRM/KMS` + `fbdev`) & Auto-Watchdog:** Pure kernel ioctl Atomic KMS ping-pong double buffering (`src/libs/graph_drm.c`) with ARM NEON RGB565→RGBA blitting, Exynos/Google Tensor (`RGBA8888`) support, Qualcomm `msm_drm` Dual-LM Source-Split (AERA Recovery), legacy `SETCRTC`/`DIRTYFB`, classic `fbdev` fallback, opt-in host-side Frame Mirror export ([`docs/FRAME-MIRROR.md`](docs/FRAME-MIRROR.md)), and an **1800 ms First-Commit Auto-Watchdog** (logs to `/tmp/ani-drm.log` and calls `_exit(77)` on broken vendor DRM drivers so `update-binary` switches automatically to `--volkey`).
- **High-Hz OLED Touch, 3-Tier Haptics, Audio & USB-C LAN:** Scans `/dev/input/event0..63`, handles Linux Multitouch Protocol Type-B (`ABS_MT_SLOT`) via a 256-entry mutex FIFO queue, supports hardware **Touch Rotation Override** (`Vol+` + `Vol-` 3s hold), **3-Tier Haptics** (`evdev EV_FF` → `leds/vibrator` → `timed_output`), zero-dep **ALSA PCM UI audio** (`src/libs/aroma_audio.c`), **USB-C LAN / Ethernet DHCP bringup** (`src/main/aroma_net.c`), persistent **`.aroma-next.conf`** preferences (`src/main/aroma_settings.c`), and async-signal-safe `SIGCONT` crash guards.
- **Automatic Structured Install Logging (`src/main/aroma_log.c`):** Automatically saves timestamped logs to `/sdcard/ANI/<ProjectName>/<ProjectName>_YYYYMMDD_HHMMSS.log` (with `/data/media/0`, `/storage/emulated/0`, `/cache`, `/tmp` fallbacks) in both `BOOTMODE=0` and `BOOTMODE=1`.
- **Single-Source Dual-Mode Configuration:** Authors write **one** `META-INF/com/google/android/aroma-config`. AROMA-Next automatically renders it as:
  - A **60–120Hz Touch GUI** in Custom Recovery (`BOOTMODE=0`), and
  - A **Native C Volume Key Selector** inside Magisk, KernelSU, and APatch apps (`BOOTMODE=1`) or on recoveries with locked/stalled display (`EXIT 77`).

### ZIP Directory Layout

```text
YourPackage.zip
├── META-INF/com/google/android/
│   ├── update-binary                 # Universal multi-arch & BOOTMODE dispatcher
│   ├── aroma-config                  # Your single UI & workflow script (Edify)
│   ├── magisk-installer              # Module bridge (Magisk + standalone KSU/APatch Recovery)
│   ├── aroma-mod-lib.sh              # Shell helper API (aroma_run_config_if_needed, systemless/RW)
│   ├── aroma-env-check.sh            # Optional recovery environment probe
│   ├── updater-script                # For ROM/Mod zips (or '#MAGISK' for modules)
│   ├── update-binary-installer       # ONLY for traditional ROM/Edify zips (omit for Magisk modules!)
│   ├── bin/
│   │   ├── aroma_installer-arm64     # Static 64-bit AROMA-Next engine
│   │   └── aroma_installer-arm32     # Static 32-bit AROMA-Next engine
│   └── aroma/
│       ├── icons/                    # Built-in UI icons (@welcome, @install, @customize, ...)
│       ├── langs/                    # Built-in localizations (en, de, ru, cn, es, fr, it, ja, he, id)
│       ├── sounds/                   # 5 UI sound packs (ani, google, miui, razer, retro) — .ogg & .wav
│       ├── splash/                   # HiDPI nostalgia splash frames (a1..a6.png)
│       ├── themes/                   # 8 bundled themes (amoled default + blacknwhite, ics, miui, miui4, touchwiz, franzyroy, generic)
│       └── ttf/                      # 7 SIL OFL fonts (Google Sans default) + DroidSansFallback.ttf
├── module.prop                       # (For Magisk / KernelSU / APatch modules)
├── customize.sh                      # (For Magisk / KernelSU / APatch modules)
└── system/                           # (Your module or ROM payload)
```

> **Important Rule for `install()` Backend Selection:**
> When `aroma-config` executes `install(...)`, the engine checks `META-INF/com/google/android/update-binary-installer` first, and if absent, falls back to `META-INF/com/google/android/magisk-installer`.
> - **Magisk / KernelSU / APatch Modules:** **Omit** `update-binary-installer` and include `magisk-installer`.
> - **ROMs / Legacy Edify ZIPs:** Include `update-binary-installer` + `updater-script`.

---

---

← [[Home]]  |  [[Home]]  |  [[2. The 4 Official ZIP Packages|Official-ZIP-Packages]] →
