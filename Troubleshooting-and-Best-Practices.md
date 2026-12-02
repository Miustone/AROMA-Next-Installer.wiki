## 11. Troubleshooting & Best Practices

- **Always use LF (`\n`) line endings** for `update-binary`, `magisk-installer`, `customize.sh`, `aroma-config`, and all `.sh`/`.prop` files (`\r\n` breaks BusyBox `ash`!).
- **Set Unix `0755` permissions** in your ZIP on `update-binary`, `magisk-installer`, `bin/aroma_installer-*`, and any bundled binaries (e.g. `system/bin/*`).
- **Write POSIX `sh` / BusyBox `ash`-compatible scripts:** Recovery `/sbin/sh` is usually BusyBox `ash`, which does not support bashisms like `[[ =~ ]]`, `< <(...)` process substitution, `$'\n'`, or `source` (use `.` instead).
- **Use `/proc/self/fd/$OUTFD` for `ui_print`:** Modern recoveries like AERA Recovery allocate `OUTFD >= 10`, where legacy shell `>&$OUTFD` redirection fails.
- **Debugging Recovery issues:** Pull `/tmp/recovery.log` via `adb pull /tmp/recovery.log` — AROMA-Next logs the detected DRM/fbdev backend, input devices, fonts, and any Edify syntax error with exact line and column numbers.
- **Zero-Freeze Safety:** If a recovery locks DRM master exclusively (`EXIT 77`), `update-binary` automatically switches to `--volkey` mode. And if an unexpected fatal signal ever occurs, AROMA-Next's async-signal-safe crash handler immediately sends `SIGCONT` to paused recovery ancestors so your recovery never hangs.

---

*Licensed under the **Apache License 2.0** — Original AROMA Installer (C) 2011–2013 Ahmad Amarullah (`amarullz`) | AROMA-Next-Installer (C) 2026 Miustone.*

---

← [[10. Building, CI & Android Bridge (AniBridge)|Building-CI-and-Android-Bridge]]  |  [[Home]]  |  [[Home]] →
