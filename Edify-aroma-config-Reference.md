## 4. Complete `aroma-config` (Edify) Reference

### Metadata, Splash, Fonts & Themes

```edify
ini_set("rom_name",    "My Awesome Mod");
ini_set("rom_version", "1.0");
ini_set("rom_author",  "YourName");
ini_set("rom_device",  "Universal arm64/arm32");
ini_set("rom_date",    "2026");

# Animated HiDPI splash (no-op in BOOTMODE=1 VolKey mode)
anisplash(
    2,
    "splash/a1", 400,
    "splash/a2", 30,
    "splash/a3", 30,
    "splash/a4", 30,
    "splash/a5", 30,
    "splash/a6", 30
);

# Typography (0 = body size 12, 1 = title size 14)
fontresload("0", "ttf/GoogleSans-Regular.ttf;ttf/Roboto-Regular.ttf;ttf/DroidSansFallback.ttf;", "12");
fontresload("1", "ttf/GoogleSans-Regular.ttf;ttf/Roboto-Regular.ttf;ttf/DroidSansFallback.ttf;", "14");

# Theme & Transition ("fade" default, "slide", "stack", "zoom", "none")
theme("blacknwhite");
ini_set("transition", "fade");
```

### Rich-Text Formatting Tags
Supported in all Touch GUI screens (and automatically stripped cleanly in `BOOTMODE=1` Volume Key mode):
- `<b>Bold</b>`, `<i>Italic</i>`, `<u>Underline</u>`
- `<#RRGGBB>Custom hex color</#>`, `<#selectbg_g>Theme accent color</#>`
- `<@center>Centered text</@>`, `<*>Bullet item</*>`

### Built-in Icons
`@welcome`, `@install`, `@installbutton`, `@customize`, `@personalize`, `@apps`, `@info`, `@alert`, `@confirm`, `@update`, `@license`, `@agreement`, `@default`, `@next`, `@back`, `@finish`, `@menu`.

### UI Widgets & `.prop` Output Formats

#### 1. `viewbox` & `checkviewbox`
```edify
viewbox("Title", "Rich-text body...", "@welcome");

checkviewbox(
    "Finished",
    "All done!",
    "@welcome",
    "Reboot device now",   # Checkbox label
    "0",                   # Initial state ("0" or "1")
    "reboot_it"            # Saved into Edify var (read via getvar("reboot_it"))
);
```
- **VolKey behavior:** `viewbox` prompts `[VOL+] Next | [VOL-] Back`; `checkviewbox` prompts `[VOL+] Yes | [VOL-] No`.

#### 2. `menubox` (Single-Tap Action Menu)
```edify
menubox(
    "Setup Mode",
    "Choose an action:",
    "@customize",
    "mode.prop",
    "Custom Setup",    "Configure every option", "@personalize",   # selected=1
    "Recommended",     "Instant 1-tap preset",   "@install",       # selected=2
    "Open Filemanager","Manage modules & files", "@apps"           # selected=3
);
```
- **Output (`mode.prop`):** `selected=1` (1-based index).
- **VolKey behavior:** `[VOL+] Next option | [VOL-] Select`.

#### 3. `selectbox` (Radio Buttons — Grouped or Ungrouped)
```edify
selectbox(
    "Install Mode",
    "Select one option per group:",
    "@install",
    "sel.prop",
    "Group Header", "", 2,               # 2 = Group header (group 1)
      "Option A", "Description A", 1,    # 1 = Default selected (selected.1=1)
      "Option B", "Description B", 0     # 0 = Unselected       (selected.1=2)
);
```
- **Output (`sel.prop`):** `selected.0=<idx>` (ungrouped) or `selected.<group>=<idx>` (grouped). Value `3` hides an item.
- **VolKey behavior:** Cycles per group with `[VOL+]`, confirms with `[VOL-]`.

#### 4. `checkbox` (Grouped Multi-Select Checkboxes)
```edify
checkbox(
    "Select Features",
    "Toggle components:",
    "@customize",
    "features.prop",
    "Core Tweaks", "", 2,                    # Group 1
      "Feature One", "Enables X", 1,         # item.1.1=1 (default ON)
      "Feature Two", "Enables Y", 0          # item.1.2=0 (default OFF)
);
```
- **Output (`features.prop`):** `item.<group>.<index>=1` or `0`.
- **VolKey behavior:** Walks each item with `[VOL+] Enable (ON) | [VOL-] Disable (OFF)`.

#### 5. `form` (Hybrid Radio Groups + Checkboxes with Named Keys — Recommended!)
```edify
form(
    "Audio Settings",
    "Mix radio groups and checkboxes on a single scrollable screen:",
    "@personalize",
    "audio.prop",
    # PROP_ID       TITLE                  SUBTITLE                     TYPE
    "samplerate",  "Output Sample Rate",   "",                          "group",
      "48000",     "48 kHz",               "Android standard",          "select",
      "96000",     "96 kHz [Recommended]", "Native Hi-Res",             "select.selected",
    "extras",      "Extra Tweaks",         "",                          "group",
      "drc_off",   "Disable DRC",          "Restores natural dynamics", "check.checked",
      "bt_hd",     "Bluetooth SBC HD",     "High bitrate dual-channel", "check"
);
```
- **Output (`audio.prop`):** Clean named key-value pairs!
  ```ini
  samplerate=96000
  drc_off=1
  bt_hd=0
  ```
- **Types:** `"group"`, `"select"`, `"select.selected"`, `"check"`, `"check.checked"`, `"hide"`.
- **VolKey behavior:** Renders each radio group as a `[VOL+] Next | [VOL-] Select` list and each checkbox as `[VOL+] Enable | [VOL-] Disable`, writing the **exact same named keys**!

#### 6. `slider` (Interactive Range Slider — Touch GUI + Volume Key Stepper!) *(New in RC5)*
```edify
slider(
    "ZRAM Swap Size",
    "Drag the slider or tap - / + to tune ZRAM capacity:",
    "@customize",
    "tuning.prop",   # Output .prop file inside $AROMA_TMP (preserves other keys!)
    "zram_mb",       # Key name written to tuning.prop
    "512",           # Minimum value (integer)
    "8192",          # Maximum value (integer)
    "512",           # Step increment (integer >= 1)
    "4096",          # Default value (integer)
    "MB"             # Optional unit suffix (10th argument)
);
```
- **Output (`tuning.prop`):** Writes `zram_mb=4096` (preserving any other keys in `tuning.prop`, so you can place multiple `slider(...)` screens into one `.prop` file!) and also returns the chosen value as a string (`"4096"`).
- **Touch GUI (`BOOTMODE=0` & `BOOTMODE=1` Android 10–17+):** Renders an elevated card with live value readout, draggable accent-filled track, tactile thumb knob, and `[- step]` / `[+ step]` fine-tune buttons. Restores the saved value automatically if the user presses Back.
- **VolKey fallback (Android <10 / headless / `AROMA_FORCE_VOLKEY=1` / `--preset`):** Renders an ASCII progress bar `[########--------] 4096 MB` with `[VOL+] +Step | [VOL-] Confirm | [Hold VOL-] Back`.

#### 7. `inputbox` (Native Touch QWERTY + Volume Key Text Editor) *(New in V26.12)*
```edify
inputbox(
    "APatch SuperKey",
    "8-63 alphanumeric chars (A-Z, a-z, 0-9), must contain letters & digits:",
    "@personalize",
    "apatch_key.prop",  # Output .prop file inside $AROMA_TMP (preserves other keys!)
    "superkey",         # Key name written to apatch_key.prop
    "",                 # Optional default/initial value (6th argument)
    "63"                # Optional max character length, 1..511 (7th argument)
);
```
- **Output (`apatch_key.prop`):** Writes `superkey=<entered_text>` (preserving other keys in the same `.prop` file) and returns the entered string directly.
- **Touch GUI (`BOOTMODE=0`):** Opens ANF's full on-screen QWERTY / uppercase / numbers+symbols keyboard directly inside the wizard flow on a themed backdrop, with Back/Cancel wizard navigation and previous-value restore on Back/Retry.
- **VolKey behavior (`BOOTMODE=1`):** Uses `--preset` / `AROMA_PRESET` automatically if supplied; otherwise offers an interactive Quick Menu (`Keep Current / Default`, 2-level group→character `Edit Text`, `Clear`, `Go Back`).

#### 8. `summary`, `preset_save` / `preset_load`, `sound`, `net_status` & `require_network` *(New in V26.12)*
```edify
# Pre-flash Material 3 review card aggregating selected .prop files (empty 4th arg scans all $AROMA_TMP/*.prop)
summary(
    "Review Your Choices",
    "Verify your selections before flashing:",
    "@confirm",
    "tuning.prop;profile.prop;features.prop"
);

# Save / reload .anipreset files (/sdcard/ANI/<Project>/<name>.anipreset, compatible with BOOTMODE=1 --preset)
preset_save("default");
preset_load("default");

# Optional zero-dependency ALSA UI micro-sounds ("tap", "ok", "warn", "done", or 16-bit PCM .wav path)
sound("ok");

# Probe internet / USB-C LAN connectivity ("online" or "offline"; pass "0" to skip DHCP bringup)
if net_status() == "online" then
    setvar("iface", ini_get("net_iface"));
endif;

# Require internet for online modules (auto-attempts USB-C LAN in Recovery; if unavailable,
# displays a clear alert instructing the user to install in Android App Mode BOOTMODE=1!)
if require_network("Online Module", "This module downloads latest components during install.") != "1" then
    exit("");
endif;
```
- **Persistent Settings (`/sdcard/.aroma-next.conf`):** Theme, Accent, Font, Transition, Haptics, UI Sounds, and Touch Rotation (`0/90/180/270` — also toggleable via hardware combo **`Vol+` + `Vol-` held 3s**) are automatically saved and restored on launch.
- **Static Config Linter:** Validate `aroma-config` before packaging via `python build.py --check-config path/to/aroma-config` (also runs automatically in `Miustone/aroma-next-action@v1`).
- **DRM/KMS Auto-Watchdog:** Guards the first DRM Atomic/SETCRTC commit (~1800 ms, override `AROMA_DRM_WATCHDOG_MS`). On hang, logs diagnostics to `/tmp/ani-drm.log` and exits with code `77` for instant `--volkey` fallback.

#### 9. Built-in Mode Detection, Live Accents, Dialogs & Flow Control
- `is_volkey()` → returns `"1"` in `BOOTMODE=1` Volume Key mode, `"0"` in Touch GUI mode! (No external shell probe needed!)
- `ini_get("volkey" | "theme" | "accent" | "slot" | "net_iface" | "net_detail" | "haptics" | "sound" | "touch_rot")`
- `accent("blue")` / `accent("emerald")` / `accent("violet")` / `accent("crimson")` / `accent("amber")` / `accent("cyan")` / `accent("mono")` / `accent("#FF6D00")` → sets a live Material You accent color (overridable anytime by the user via the 3-dot menu!)
- `textbox(title, desc, ico, text)` / `agreebox(title, desc, ico, text, agree_label, unchk_alert)`
- `alert(title, text [, ico, ok_label])`
- `confirm(title, text [, ico, yes_label, no_label])` → returns `"yes"` or `"no"`
- `textdialog(title, text [, ok_label])`
- `pleasewait(text)` → shows busy overlay (automatically ensures fonts/theme are loaded first!)
- `ziptotmp("META-INF/com/google/android/probe.sh", "probe.sh")` → extracts to `$AROMA_TMP/probe.sh`
- `exec("/sbin/sh", "/tmp/aroma/probe.sh")` → runs script (in `BOOTMODE=1`, auto-maps `/sbin/sh`→`/system/bin/sh` and `/tmp/aroma/`→`$AROMA_TMP/`), saves stdout/stderr to `getvar("exec_buffer")`
- `prop("file.prop", "key")` / `file_getprop("/abs/path", "key")` / `readtmpfile("summary.txt")` / `writetmpfile("out.txt", "data")`
- `setvar("k", "v")` / `getvar("k")` / `appendvar("k", "v")`
- `gotolabel("menu");` + `goto("menu");` / `back("1");`
- `filemanager();` or `filemanager("/data/adb/modules");`
- `install(title, desc, ico [, finish_desc])` → returns backend exit code string (`"0"` on success)
- `wizard("META-INF/com/google/android/aroma/my-wizard.json")` → launches a declarative JSON/JSONC wizard flow from inside Edify *(New in V26.12-RC5)*
- `reboot("onfinish");`

---

### 4b. Declarative Wizard Mode (`ani-wizard.json`) *(New in V26.12-RC5)*

Alongside 100% backwards-compatible classic Edify (`aroma-config`), `ANI` now ships a zero-dependency **Declarative JSON/JSONC Wizard Engine** (`src/libs/ani_json.c`, `src/libs/ani_wizard_eval.c`, `src/ui/aui_wizard.c`):

- **Zero-Boilerplate Auto-Detection:** Drop `META-INF/com/google/android/ani-wizard.json` (or `META-INF/com/google/android/aroma/ani-wizard.json`) into your ZIP — `ANI` detects and launches it automatically without needing an `aroma-config`! (Or call `wizard("path/in/zip.json")` from an existing `aroma-config`.)
- **JSONC Friendly:** Supports `//` line comments, `/* ... */` block comments, trailing commas, and full UTF-8 `\uXXXX` escapes.
- **Built-In Features:**
  - **Top-Level Metadata & Appearance:** `title`, `version`, `author`, `device`, `theme`, `accent`, `font`, `transition`, `output_prop` (default `wizard.prop`), `output_env` (default `install.env` — POSIX single-quote escaped `export KEY='val'`, safe to `. "$AROMA_TMP/install.env"` in `customize.sh` / `update-binary-installer`!).
  - **Shell Probes & Defaults:** Run `probes[]` once on launch (`{ "key": "android_sdk", "cmd": "getprop ro.build.version.sdk", "default": "35" }`) and pre-seed `defaults{}` + built-ins (`slot`, `bootmode`, `volkey`, `dpi`, `arch`, `ani_version`).
  - **Conditional Logic (`visible_if`):** Supported on both pages and individual items (`==`, `!=`, `>=`, `<=`, `>`, `<`, `~=` substring, `!`, `&&`, `||`, `(...)`).
  - **Template Interpolation (`{{key}}` / `{{key|fallback}}`):** Works in titles, subtitles, body text, and item labels.
  - **Supported Page `type`s:** `welcome` / `viewbox`, `textbox` / `agreebox`, `selectbox` / `radio`, `checkbox`, `menubox` (with `jump_to`), `slider`, `input` / `inputbox`, `summary`, `confirm`, `alert`, `filemanager`, `install`, `reboot`.
  - **Full Dual-Mode Parity:** Automatically renders in 60–120Hz 32-Bit Touch GUI (`BOOTMODE=0` & `BOOTMODE=1` Android 10–17+) AND Volume-Key Mode (`--volkey`) with stack-based Back navigation!
- **Complete Working Example:** See [`docs/examples/ani-wizard.json`](docs/examples/ani-wizard.json).
- **Static Linter & Host Unit Tests:**
  ```sh
  python3 build.py --check-config docs/examples/ani-wizard.json
  gcc -std=c11 -Wall -Wextra -Werror tests/test_wizard_json.c src/libs/ani_json.c src/libs/ani_wizard_eval.c -o /tmp/test_wizard_json && /tmp/test_wizard_json
  ```

---

---

← [[3. BOOTMODE=0, BOOTMODE=1 Touch GUI & EXIT 77|Android-BOOTMODE-and-Recovery-Engine]]  |  [[Home]]  |  [[5. Building Magisk / KSU / APatch Modules|Building-Magisk-KSU-APatch-Modules]] →
