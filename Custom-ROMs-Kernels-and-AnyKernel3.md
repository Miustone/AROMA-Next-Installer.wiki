## 7. Building Custom ROMs, Kernels & Traditional Flashable Mods

Start from **`AROMA-Next-Installer.zip`** (which includes `update-binary-installer` and `updater-script` instead of `magisk-installer`):

1. Place your ROM/Kernel installer binary at `META-INF/com/google/android/update-binary-installer` (can be an `arm64`/`arm32` `update-binary` ELF or shell script!).
2. Place your Edify script at `META-INF/com/google/android/updater-script` (or handle flashing inside your shell `update-binary-installer`).
3. Customize `META-INF/com/google/android/aroma-config` to ask for kernel variant, GApps, debloat list, etc.
4. Read the user's choices from `/tmp/aroma/*.prop` inside `updater-script` (via `file_getprop("/tmp/aroma/customize.prop", "item.1.1")`) or inside your shell installer!
5. Drive AROMA's live progress bar & section titles from your backend installer:
   ```sh
   # Write to /proc/self/fd/$OUTFD (works even on high FDs >= 10 like AERA Recovery!)
   printf 'set_progress 0.45\n' > "/proc/self/fd/$OUTFD"
   printf 'ui_print @Flashing Kernel & Modules...\nui_print\n' > "/proc/self/fd/$OUTFD"
   printf 'ui_print - Extracting boot.img...\nui_print\n' > "/proc/self/fd/$OUTFD"
   ```
   - Any `ui_print` line prefixed with **`@`** updates the bold accent progress header above the progress bar!
   - When installation finishes, AROMA automatically shows a **Save Logs** button that saves the full timestamped log to `<zipfile>.log.txt`.

---

---

← [[6. Systemless-First & Optional Direct RW|Systemless-and-Direct-RW-Mode]]  |  [[Home]]  |  [[8. AROMA-Next-Filemanager (ANF)|AROMA-Next-Filemanager-ANF]] →
