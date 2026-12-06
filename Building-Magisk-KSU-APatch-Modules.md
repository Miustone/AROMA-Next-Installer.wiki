## 5. Building Magisk / KernelSU / APatch Modules (Single Config, Zero MMT-Extended)

Starting from **`AROMA-Next-Magisk-Template.zip`** (or `templates/magisk/` in this repository), you do **not** need MMT-Extended or any separate Volume Key shell script.

### Step 1: Write `module.prop`
```ini
id=my_awesome_mod
name=My Awesome Mod
version=v1.0
versionCode=100
author=YourName
description=Configured via AROMA-Next Touch GUI in Recovery and native Volume Key Selector in Android App.
```

### Step 2: Write ONE `META-INF/com/google/android/aroma-config`
Tip: Check `AROMA_VOLKEY` in any startup probe script to adapt wording or hide Recovery-only options (like `filemanager()`) when running in `BOOTMODE=1`!

```sh
# Inside your startup probe script (extracted via ziptotmp + exec):
is_volkey=0
[ "$AROMA_VOLKEY" = "1" ] || [ "$BOOTMODE" = "true" ] || [ "$BOOTMODE" = "1" ] && is_volkey=1
echo "is_volkey=$is_volkey" > "${AROMA_TMP:-/tmp/aroma}/env.prop"
```

### Step 3: Write a Clean `customize.sh`
```sh
SKIPUNZIP=0

# 1. Load AROMA-Next helper library
unzip -qjo "$ZIPFILE" "META-INF/com/google/android/aroma-mod-lib.sh" -d "$TMPDIR" >/dev/null 2>&1
. "$TMPDIR/aroma-mod-lib.sh"

# 2. ONE LINE: In BOOTMODE=1 (Magisk / KernelSU / APatch App), automatically
#    runs your aroma-config through AROMA-Next's native Volume Key Selector!
#    In Recovery (BOOTMODE=0), AROMA Touch GUI already ran so this returns immediately.
aroma_run_config_if_needed

AROMA_PROP_DIR="${AROMA_TMP:-/tmp/aroma}"

read_prop() {
  grep -E "^${2}=" "$AROMA_PROP_DIR/$1" 2>/dev/null | head -n1 | cut -d'=' -f2- | tr -d '\r'
}

# 3. Read choices (identical whether picked via Touch GUI or Volume Keys!)
RATE="$(read_prop audio.prop samplerate)"
DRC_OFF="$(read_prop audio.prop drc_off)"

# 4. Drive AROMA's animated progress bar in Recovery (no-op in App mode)
aroma_progress 0.30 "Applying systemless configuration..."
aroma_mod_init "systemless" "$MODPATH" 1 || abort "Init failed"

[ -n "$RATE" ] && aroma_mod_edit_prop "persist.audio.samplerate" "$RATE"
[ "$DRC_OFF" = "1" ] && aroma_mod_edit_prop "vendor.audio.drc.enable" "false"

# 5. Clean installer helpers from $MODPATH so only clean module payload remains
aroma_progress 0.90 "Cleaning up & setting permissions..."
rm -rf "$MODPATH/META-INF" 2>/dev/null || true
set_perm_recursive "$MODPATH" 0 0 0755 0644
aroma_progress 1.00 "Installation complete!"
```

### Real-World Reference Implementation
See **[Miustone/NLSound (AROMA-Next Edition)](https://github.com/Miustone/NLSound)** — a full real-world port of the 15-option NLSound audio module using **zero MMT-Extended**, live hardware probing, 4-page Touch Wizard + 1-Tap Preset + 1-Tap Profile Restore, automatic `BOOTMODE=1` Volume Key mode, and real-time AROMA progress updates.

---

---

← [[4. Complete aroma-config (Edify) Reference|Edify-aroma-config-Reference]]  |  [[Home]]  |  [[6. Systemless-First & Optional Direct RW|Systemless-and-Direct-RW-Mode]] →
