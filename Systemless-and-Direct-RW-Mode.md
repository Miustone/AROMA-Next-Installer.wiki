## 6. Systemless-First Modding & Optional Direct RW Mode

Modern Android (10–16+) uses **EROFS** (kernel-enforced read-only) or `shared_blocks` `ext4` inside dynamic `super` partitions guarded by `dm-verity`.

`aroma-mod-lib.sh` provides a unified API that works safely in **both** modes:

| Helper Function | Systemless Mode (Default & Recommended) | Direct RW Mode (Pre-converted RO2RW/SystemRW only) |
| :--- | :--- | :--- |
| `aroma_mod_init <mode> <modpath> [fallback]` | Initializes `$MODPATH` overlay (`systemless`). | Probes writability via `aroma_probe_rw()`; safely falls back to `systemless` if partition is EROFS/RO and `fallback=1`. |
| `aroma_mod_edit_prop <key> <val>` | Appends/updates `$MODPATH/system.prop`. | Backs up `build.prop` (`.aroma.bak`) and edits in place. |
| `aroma_mod_copy <src> <rel_dst> [mode]` | Copies into `$MODPATH/system/...` (normalizing `vendor/`, `product/`, `system_ext/`, `odm/`). | Backs up target and copies directly onto the live partition. |
| `aroma_mod_delete <rel_dst> [dir\|file\|auto]` | Creates `.replace` (Magisk) or `mknod c 0 0` whiteout (KernelSU / APatch). | Deletes target directly from the RW partition. |
| `aroma_mod_patch_file <rel_dst> <sed_expr>` | Copies read-only stock file into `$MODPATH/...` and runs `sed -i`. | Backs up target and runs `sed -i` live. |
| `aroma_progress <0.0..1.0> <header>` | Sends `set_progress` and `ui_print @Header` to AROMA-Next Touch GUI. | Same. |
| `aroma_net_check` | Verifies internet reachability (auto-attempts USB-C LAN DHCP bringup in Recovery; prints clear `BOOTMODE=1` instruction if offline). | Same. |

---

---

← [[5. Building Magisk / KSU / APatch Modules|Building-Magisk-KSU-APatch-Modules]]  |  [[Home]]  |  [[7. Custom ROMs, Kernels & AnyKernel3|Custom-ROMs-Kernels-and-AnyKernel3]] →
