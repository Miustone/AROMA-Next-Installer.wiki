## 9. Themes, Live Accents, Material 3 Icons, Status Bar & PNG Screenshots

- **Android-Style Top Status Bar:** Displays live **clock** (left of center punch-hole camera) and **Active A/B Slot + Battery %** (right of camera) above the titlebar across both the installer wizard and Filemanager.
- **Material 3 You Icons:** All 17 built-in ANI icons (`@welcome`, `@info`, `@install`, `@apps`, `@personalize`, `@customize`, `@update`, `@alert`, `@confirm`, `@agreement`, `@license`, `@default`, and navigation controls) are redesigned as 4x-supersampled Material 3 tonal squircles & rounded strokes.
- **Streamlined 3-Dot Menu:** **`About` → `Appearance` → `Presets (.anipreset)` → `Filemanager` → `Exit` → `Back`**.
- **Persistent Settings (`/sdcard/.aroma-next.conf`):** Every change made in `Appearance` (Theme, Accent, Font, Transition, Haptics, UI Sounds, Touch Rotation) is automatically saved to `/sdcard/.aroma-next.conf` (fallbacks `/data/media/0/.aroma-next.conf` → `/data/adb/aroma-next.conf`) and restored on launch across both `ANI` and `ANF`.
- **1-Tap Instant Live Switching & Hardware Controls (`3-Dot → Appearance`):**
  - **8 Themes:** `AMOLED Modern` *(Pure OLED black + Material You surfaces)*, `Black & White`, `ICS`, `MIUI 4`, `MIUI`, `TouchWiz`, `Franzyroy`, `Generic`.
  - **8 Live Accent Colors:** `Theme Default`, `Pixel Blue`, `Monochrome White`, `Emerald Green`, `Crimson Red`, `Warm Amber`, `Electric Violet`, `Ice Cyan` (plus custom hex via `accent("#RRGGBB");`).
  - **7 SIL OFL Fonts:** `Google Sans` *(Default)*, `Roboto`, `Inter`, `Plus Jakarta Sans`, `Outfit`, `Ubuntu`, `JetBrains Mono` — all backed by `DroidSansFallback.ttf`, FreeType 2.15.0, and RFC 3629 `minutf8`.
  - **5 VSYNC-Locked 60–120Hz Transitions:** `Fade` *(Default)*, `Slide`, `Stack`, `Zoom`, `None`.
  - **OLED-Safe Screen Brightness Slider (auto-hidden if unsupported):** Controls `/sys/class/backlight/*` (fallback `/sys/class/leds/lcd-backlight`) with an enforced **5% minimum brightness floor**.
  - **3-Tier Haptics Toggle (auto-hidden if no vibrator driver):** Probes `evdev EV_FF` (`FF_RUMBLE`) → `/sys/class/leds/vibrator` → `/sys/class/timed_output/vibrator/enable` for subtle 10–15 ms tactile feedback.
  - **Zero-Dependency UI Sound Packs (`3-Dot → Appearance → Sound Pack`, auto-hidden if no `/dev/snd/pcm*p` node):** Pure Linux kernel ALSA PCM + Control Mixer ioctls (`<sound/asound.h>`) with conservative speaker unmuting, native **Ogg Vorbis (`.ogg`)** decoding via public-domain `stb_vorbis`, and 16-bit PCM **`.wav`** playback. Ships with **5 selectable packs** (**`AROMA-Next Signature`**, **`Google Pixel`**, **`MIUI Nature`**, **`Razer Gaming`**, **`Console Retro`**, plus **`Silent`**) — tapping any pack plays a live preview chime! Custom packs live under `aroma/sounds/<pack>/<event>.{ogg,wav}` using the unified 10-event standard: `boot`, `tap`, `select`, `deselect`, `back`, `key`, `ok`, `warn`, `done`, `shutter`.
  - **Touch Rotation Override (`0° / 90° / 180° / 270°`):** Switchable in `Appearance` **or** by holding **`Vol+` + `Vol-` simultaneously for 3 seconds** (for tablets/ports with rotated touch panels; keeps `Vol-Down + Power` screenshots untouched).
- **1-Tap Preset Export & Reload (`3-Dot → Presets` & `preset_save` / `preset_load`):** Save current wizard selections into `/sdcard/ANI/<Project>/<name>.anipreset` (automatically excluding secret/internal props such as `apatch_key.prop`) and reload them later in Touch GUI or `BOOTMODE=1 --preset`.
- **Lossless PNG Screenshots in Recovery:** Press **`Vol-Down + Power`** on any screen! ANI flashes a thread-safe white shutter frame (`ag_refreshlock`), suppresses accidental touches, and encodes a **lossless 24-bit PNG** (~150–350 KB instead of 9 MB BMP) via `libpng 1.6.59` into `/sdcard/Pictures/AROMA-Next/AROMA-Next-NNN.png` (falling back beside the ZIP if `/sdcard` is encrypted).

### Unattended Preset Mode (`--preset <file>` / `AROMA_PRESET`)
In `BOOTMODE=1` (or automated OTA/CI flashing), pass `--preset /path/to/preset.prop` (or set `AROMA_PRESET=/path/to/preset.prop`) to auto-apply answers without waiting for Volume Key presses:
```ini
# Format: <propfile>:<key>=<value> (or plain <key>=<value> fallback)
demo_hub.prop:selected=1
tuning.prop:zram_mb=4096
checkbox_demo.prop:item.1.1=1
```

---

---

← [[8. AROMA-Next-Filemanager (ANF)|AROMA-Next-Filemanager-ANF]]  |  [[Home]]  |  [[10. Building, CI & Android Bridge (AniBridge)|Building-CI-and-Android-Bridge]] →
