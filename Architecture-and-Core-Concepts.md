## 1. Architecture & Core Concepts

**AROMA-Next-Installer** revives Ahmad Amarullah's classic AROMA Installer for modern Android devices while solving every architectural barrier introduced since Android 10:

- **Pure Static Native Binaries (`arm64-v8a` + `armeabi-v7a`):** Zero shared-library dependencies (`libdrm.so`, `libasound.so`, `libc++`, etc. are not required). Built with Android NDK r27c or `zig cc` (`aarch64-linux-musl` / `arm-linux-musleabihf`), vendoring **`zlib 1.4`**, **`libpng 1.6.59`** (ARM NEON), **`FreeType 2.15.0`**, RFC 3629 **`minutf8`**, `stb_vorbis`, and zero-dep JSONC parser **`ani_json.c`**.
- **Native 32-Bit ARGB8888 + Double-Buffer Dirty-Rects + 128-Bit ARM NEON SIMD (`src/libs/aroma_graph.c`, `src/libs/neon/blt_neon.c`):** Full TrueColor 32-bit `CANVAS` internals (`0xAARRGGBB`, zero 16-bit RGB565 banding or dithering), true 24-bit lossless PNG screenshots, double-buffer-coherent dirty-rect blitting across DRM/Android swaps, and 128-bit NEON SIMD fills, alpha blending, gradients, fades, and channel swizzling for **both** `arm64-v8a` and `armeabi-v7a` (while retaining legacy 16-bit `fbdev` compatibility).
- **Triple Display Engine (`DRM/KMS` + `fbdev` + Android `SurfaceControl`) & Auto-Watchdog:** Pure kernel ioctl Atomic KMS ping-pong double buffering (`src/libs/graph_drm.c`), Exynos/Google Tensor (`RGBA8888`) support, Qualcomm `msm_drm` Dual-LM Source-Split & split-display auto-detection + AOSP recovery DRM master takeover (PR #4 by `@ArKT-7`), Tablet UI & Font Scaling (PR #5 by `@ArKT-7`), Android 10–17+ `SurfaceControl` + `AudioTrack` bridge (`src/libs/graph_android.c`), opt-in host-side Frame Mirror export ([`docs/FRAME-MIRROR.md`](docs/FRAME-MIRROR.md)), and an **1800 ms First-Commit Auto-Watchdog** (logs to `/tmp/ani-drm.log` and exits `77` for instant `--volkey` fallback).
- **High-Hz OLED Touch, 3-Tier Haptics, Audio, USB-C LAN & AOSP Recovery Safety:** Scans `/dev/input/event0..63`, handles Linux Multitouch Protocol Type-B (`ABS_MT_SLOT`) via a 256-entry mutex FIFO queue, supports Full-Screen + Touch Rotation (`0°/90°/180°/270°`, `Vol+` + `Vol-` 3s hold), **3-Tier Haptics** (`evdev EV_FF` `FF_PERIODIC`/`FF_RUMBLE` → `leds/vibrator` → `timed_output`), zero-dep **ALSA PCM + Android `AudioTrack`** UI audio (`src/libs/aroma_audio.c`), **USB-C LAN / Ethernet DHCP bringup** (`src/main/aroma_net.c`), `statfs()` unmounted ramdisk stub protection & flash-free `sys.powerctl` reboot flow (PR #6 by `@ArKT-7`), persistent **`.aroma-next.conf`** preferences (`src/main/aroma_settings.c`), and async-signal-safe `SIGCONT` crash guards.
- **Modular Source Architecture (`V26.12-RC5`):** Cleanly decoupled into `src/ui/` (`aui_theme.c`, `aui_props.c`, `aui_pages.c`, `aui_wizard.c`), `src/anf/` (`anf_fs.c`, `anf_rescue.c`), `src/controls/` (`aroma_controls.c`, `aroma_dialogs.c`, `aroma_appearance_ui.c`, plus individual control widgets), `src/edify/` (reentrant handwritten C11 lexer/parser & AST destructor `FreeExpr`, zero 1024-byte string overflow, replacing 104 KB of 2009 Flex/Bison boilerplate), `src/aroma_mem.h` (strict-aliasing-safe `free()`, overflow-checked `calloc()`, thread-safe debug allocator), and `src/libs/` (`aroma_graph.c`, `neon/blt_neon.c`, `ani_json.c`, `ani_wizard_eval.c`, etc.).
- **Dual Configuration Frontends (Classic Edify + Declarative `ani-wizard.json`):** Authors can write either a classic `META-INF/com/google/android/aroma-config` (100% backwards-compatible) OR a modern declarative `META-INF/com/google/android/ani-wizard.json` (or invoke `wizard("...")` from Edify!). Both automatically render as:
  - A **60–120Hz 32-Bit Touch GUI** in Custom/AOSP Recovery (`BOOTMODE=0`) and Android 10–17+ Root Apps (`BOOTMODE=1`), and
  - A **Native C Volume Key Selector** on Android <10, headless ADB runs, `--preset`, or locked displays (`EXIT 77`).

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
