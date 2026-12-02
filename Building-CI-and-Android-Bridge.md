## 10. Building from Source, Packaging & CLI Testing

### Option 1: Cross-Compile Locally with Zig (`zig cc`) & Static Edify Config Linter
```sh
# Validate one or more aroma-config files for balanced parens/quotes/if-endif & registered Edify calls:
python build.py --check-config path/to/aroma-config

# Cross-compile static arm64 + arm32 binaries and package all 4 ZIPs:
python build.py --zig /path/to/zig --arch arm64 arm32
```
Outputs static stripped binaries to `out/bin/` and all 4 ZIPs to `dist/`.

### Option 2: Android NDK (`ndk-build`)
```sh
ndk-build NDK_PROJECT_PATH=. APP_BUILD_SCRIPT=Android.mk NDK_APPLICATION_MK=Application.mk -j$(nproc)
```

### Option 3: Reusable GitHub Action (`Miustone/aroma-next-action@v1`) — Recommended for Module & Kernel Authors
Instead of committing ~5 MB of `aroma_installer-*` binaries and UI assets into your own repository, let **[Miustone/aroma-next-action](https://github.com/Miustone/aroma-next-action)** download the latest official `ANI` release and merge your repository files into a flashable ZIP automatically in GitHub Actions:

```yaml
name: Build Flashable ZIP with ANI
on: [push, release]

jobs:
  package:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Package with AROMA-Next-Installer (ANI)
        id: ani
        uses: Miustone/aroma-next-action@v1
        with:
          source_dir: .
          template: magisk          # magisk | anykernel3 | installer | none
          aroma_version: latest     # or pin e.g. V26.12-RC1
          architectures: arm64,arm32
          check_config: 'true'      # Static Edify aroma-config linter (default: true)
          output_zip: dist/MyModule-AROMA.zip
          github_token: ${{ secrets.GITHUB_TOKEN }}

      - uses: actions/upload-artifact@v4
        with:
          name: MyModule-AROMA
          path: ${{ steps.ani.outputs.zip_path }}
```

For **AnyKernel3 custom kernels**, start from **[Miustone/AROMA-Next-AnyKernel3](https://github.com/Miustone/AROMA-Next-AnyKernel3)** (Android 10–16+ GKI 2.0 & Non-GKI ready) and set `template: anykernel3` in the Action above!

### Option 4: Building `ANI` Itself via GitHub Actions
Push to `main` (updates rolling `latest` pre-release) or push a version tag `V*` / `v*` (creates a versioned GitHub Release; tags containing `-PRE` or `-TEST` are automatically marked pre-release).

### Booted Android (`BOOTMODE=1`) Live Touch GUI & Stereo Speaker Audio (`AniBridge`)
Starting with **V26.12-RC3**, flashing any ANI module or standalone ZIP inside **Magisk, KernelSU, or APatch Manager** on **Android 10–17+ (API 29–37+)** automatically opens the **full 60–120Hz Material 3 Touch GUI + Stereo Speaker Audio** directly over Android — no separate app required:

- **Embedded 6.8 KB Pure-Public-API DEX (`android-bridge/src/com/aroma/next/AniBridge.java` → `src/libs/ani_bridge_dex.h`):** Compiled straight into `aroma_installer` and extracted read-only (`0444`) at runtime. Spawned via `/system/bin/app_process64` (auto-restoring `BOOTCLASSPATH` from `/init.environ.rc` under stripped `ksud`/`apd` environments).
- **Display & Timezone:** Creates a fullscreen top-layer `SurfaceControl` (`PixelFormat.RGBA_8888`, `0x7fffffff` z-order) fed from a shared `mmap` framebuffer (`~3–4 ms` per 1440×3120 frame on Pixel 7 Pro / Android 17), reports exact panel resolution, refresh rate, and local device timezone offset (`TimeZone.getDefault()`).
- **Stereo Speaker Audio (`AudioTrack`):** Decoded `.ogg` / `.wav` / synth PCM from all 5 Sound Packs plays natively through Android's `AudioTrack` (`USAGE_MEDIA` / `CONTENT_TYPE_SONIFICATION`), enabling full internal stereo speaker audio on Pixel Tensor, Snapdragon, Exynos, and MediaTek devices.
- **Exclusive Input Capture & Safety:** Uses `EVIOCGRAB` on touchscreen & key `evdev` streams while ANI is open so zero taps or volume presses leak through to Magisk/KSU/APatch underneath (automatically released by the kernel on exit or crash, plus async-signal-safe pipe teardown & `IPowerManager.userActivity` keep-awake).
- **Zero-Failure Fallback & Overrides:** Automatically falls back in-process to `--volkey` on Android <10, screen-off/headless installs, or when `AROMA_FORCE_VOLKEY=1` / `--preset <file>` is set. Set `AROMA_ANDROID_DEBUG=1` to inspect bridge diagnostics, or rebuild the DEX header anytime via `python android-bridge/build_bridge.py`.
- **Universal Root-App Bridge & 1-Tap Recovery Handover (`handover_to_recovery`):**
  - `Miustone/aroma-next-action@v1` (`universal_root_app: 'true'`, default) automatically injects a self-cleaning `module.prop` + `SKIPUNZIP=1` `customize.sh` into `anykernel3` & `installer` ZIPs so they can be launched directly inside Magisk, KernelSU & APatch Manager without leaving a stub module.
  - Edify scripts can query `ini_get("bootmode")` (`"1"` in Android, `"0"` in Recovery) or `ini_get("android_gui")` and call `handover_to_recovery([title [, desc [, auto_reboot]]])` to save all choices to `.handover.anipreset`, write `/cache/recovery/openrecoveryscript`, and reboot cleanly into Custom Recovery for automatic unattended `--preset` flashing.

### Automated Testing of `BOOTMODE=1` Volume Key Mode via ADB
You can test any module's `aroma-config` in Volume Key Mode directly from a PC without tapping physical buttons using `AROMA_VK_STDIN=1`:
```sh
adb push YourModule.zip /sdcard/YourModule.zip
adb shell '
  mkdir -p /data/local/tmp/vk
  unzip -o /sdcard/YourModule.zip META-INF/com/google/android/bin/aroma_installer-arm64 -d /data/local/tmp/vk >/dev/null
  chmod 755 /data/local/tmp/vk/META-INF/com/google/android/bin/aroma_installer-arm64
  printf "++-\n" | AROMA_VK_STDIN=1 AROMA_TMP=/data/local/tmp/aroma_test \
    /data/local/tmp/vk/META-INF/com/google/android/bin/aroma_installer-arm64 \
    --volkey --config-only --plain 3 1 /sdcard/YourModule.zip
  cat /data/local/tmp/aroma_test/*.prop
'
```

---

---

← [[9. Themes, Accents, Sounds & Rotation|Themes-Accents-Sounds-and-Rotation]]  |  [[Home]]  |  [[11. Troubleshooting & Best Practices|Troubleshooting-and-Best-Practices]] →
