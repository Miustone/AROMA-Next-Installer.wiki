## 3. Dual-Mode Engine: `BOOTMODE=0` vs. `BOOTMODE=1` & `EXIT 77`

One of the biggest pain points in Android modding has always been maintaining **two separate installers** — an AROMA Touch GUI for Recovery and a bash Volume Key script (like MMT-Extended) for Magisk/KernelSU/APatch apps.

**AROMA-Next solves this natively inside the C engine (`src/main/aroma_volkey.c`).**

### Execution Flow Across Every Environment

```mermaid
flowchart TD
    Z["Flash ZIP"] --> ENV{"Where is it flashed?"}

    ENV -->|"Custom Recovery (BOOTMODE=0)\nTWRP / OrangeFox / AERA"| UB0["update-binary"]
    UB0 --> BIN0["aroma_installer-arm64/32\n(Touch GUI Mode)"]
    BIN0 -->|"DRM/fbdev OK"| GUI["60-120Hz Touch GUI\nreads aroma-config\nwrites /tmp/aroma/*.prop"]
    GUI -->|"install() called"| MI0["magisk-installer (AROMA_DONE=1)\nor update-binary-installer"]
    MI0 --> CUST0["customize.sh reads $AROMA_TMP/*.prop\n(drives AROMA progress bar)"]

    BIN0 -->|"Display Locked\n(EXIT 77)"| VK77["aroma_installer --volkey\n(Native C VolKey Fallback)"]
    VK77 --> MI0

    ENV -->|"Magisk App (BOOTMODE=1)"| UB1["update-binary sees BOOTMODE=true"]
    UB1 --> MI1["magisk-installer -> util_functions.sh\n-> customize.sh"]

    ENV -->|"KernelSU / APatch App (BOOTMODE=1)\n(skips update-binary)"| CUST1["customize.sh directly"]
    MI1 --> CUST1
    CUST1 --> HOOK["aroma_run_config_if_needed\n(sees AROMA_DONE != 1)"]
    HOOK --> VK1["aroma_installer --volkey --config-only\nreads SAME aroma-config\nwrites $AROMA_TMP/*.prop"]
    VK1 -->|"stops cleanly at install()"| APPLY["customize.sh reads $AROMA_TMP/*.prop\nand applies module changes"]
```

### Key Technical Differences Between `BOOTMODE=0` and `BOOTMODE=1`

| Aspect | Recovery Touch GUI (`BOOTMODE=0`) | Android App VolKey Mode (`BOOTMODE=1`) |
| :--- | :--- | :--- |
| **Display Ownership** | Recovery releases/shares DRM master or `fbdev`; AROMA pauses ancestor `recovery`/`twrp` (`SIGSTOP`) and renders directly at 60–120Hz. | Android `SurfaceFlinger` owns the display permanently. AROMA skips `ag_init()` and never sends `SIGSTOP` to Android processes. |
| **Input Method** | Full touchscreen (`ABS_MT_SLOT` Type-B) + hardware keys + `Vol-Down + Power` screenshots. | Pure Linux `/dev/input/event0..63` `KEY_VOLUMEUP` / `KEY_VOLUMEDOWN` (120ms debounce, zero `EVIOCGRAB`). |
| **Output Channel** | Visual framebuffer UI + progress pipe to Recovery `OUTFD`. | Clean 48-column UTF-8 word-wrapped text via Magisk `OUTFD` (`ui_print`) or direct `stdout` (`--plain` in KernelSU/APatch). |
| **Temp Directory (`AROMA_TMP`)** | `/tmp/aroma` (with `/tmp/aroma-data` symlink). | `/dev/tmp/aroma` or `$TMPDIR/aroma` (since booted Android 10–16 lacks a writable `/tmp`). |
| **Shell in `exec()`** | `/sbin/sh` (or whatever binary you pass). | Automatically falls back `/sbin/sh` → `/system/bin/sh` if `/sbin/sh` doesn't exist, and rewrites `/tmp/aroma/...` arguments to runtime `$AROMA_TMP/...`! |
| **Environment Variable** | `AROMA_VOLKEY=0`, `AROMA_DONE=1` (inside `install()`). | `AROMA_VOLKEY=1`, `AROMA_DONE=1` (after `aroma_run_config_if_needed`). |
| **Filemanager** | Full 4-tab Touch Filemanager & Module Manager. | Gracefully reports Touch GUI required (or hide the menu item when `AROMA_VOLKEY=1`!). |
| **Reboot** | Optional `checkviewbox` + `reboot("onfinish");`. | Skipped cleanly (`--config-only` exits at `install()`; Magisk/KSU/APatch app provides the Reboot button). |

### Binary CLI Flags & Environment Variables

```sh
# Standard Recovery Touch GUI (returns 77 if display cannot be acquired)
aroma_installer-arm64 <api> <outfd> <zipfile>

# Full Volume Key Mode (runs aroma-config + executes install() backend)
aroma_installer-arm64 --volkey <api> <outfd> <zipfile>

# Config-Only Volume Key Mode (runs aroma-config up to install(), preserves $AROMA_TMP/*.prop)
aroma_installer-arm64 --volkey --config-only <api> <outfd> <zipfile>

# Plain stdout output (for KernelSU / APatch / ADB testing instead of recovery ui_print pipe)
aroma_installer-arm64 --volkey --config-only --plain 3 1 <zipfile>
```

| Environment Variable | Effect |
| :--- | :--- |
| `AROMA_TMP` | Overrides the runtime temp directory where `.prop`, `.var`, and extracted helper scripts live. |
| `AROMA_VOLKEY` | Set automatically by AROMA (`1` in Volume Key Mode, `0` in Touch GUI) and passed to all `exec()` scripts. Can also force VolKey mode when pre-set to `1`. |
| `AROMA_CONFIG_ONLY` | Equivalent to `--config-only` when set to `1`. |
| `AROMA_PLAIN` | Equivalent to `--plain` when set to `1`. |
| `AROMA_DONE` | Exported as `1` after configuration completes so `aroma_run_config_if_needed` never prompts twice. |
| `AROMA_VK_STDIN` | Set to `1` for automated/headless testing via `stdin` (`+`/`u`/`1` = Vol+, `-`/`d`/`2`/`Enter` = Vol-). |
| `AROMA_PRESET` | Path to a `.anipreset` / `.prop` preset file for unattended `BOOTMODE=1` replay (same as `--preset <file>`). |
| `AROMA_DRM_WATCHDOG_MS` | Overrides the first-commit DRM/KMS watchdog timeout in milliseconds (default `1800`, range `400..15000`, `0` disables). |
| `AROMA_MIRROR*` | Opt-in host-side seqlock frame mirror export (`AROMA_MIRROR`, `AROMA_MIRROR_EVENT`, `AROMA_MIRROR_SIZE`, `AROMA_MIRROR_KEEP_PARENT`, `AROMA_MIRROR_LOG`) — see [`docs/FRAME-MIRROR.md`](docs/FRAME-MIRROR.md). |

---

---

← [[2. The 4 Official ZIP Packages|Official-ZIP-Packages]]  |  [[Home]]  |  [[4. Complete aroma-config (Edify) Reference|Edify-aroma-config-Reference]] →
