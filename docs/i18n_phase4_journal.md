# Phase 4 Development Journal — i18n for v3.6.0

**Branch:** `i18n-phase-4` (at `ad90a66` before this handoff update)  
**Base:** `upstream/main` at `93e65c8` (`v3.6.0` + `desktop-preview-0.1.8` sync; upstream now has `v3.6.1` at `a4ef490`)  
**Plan:** [`docs/i18n_phase4_plan.md`](i18n_phase4_plan.md)  
**Current status:** **Waiting for physical validation** (A7R III v3.10)  
**Date:** 2026-12-29

---

## Status Snapshot

| Batch | Focus | Status |
|---|---|---|
| **4.1** | Audit & policy lock | **Done** |
| **4.2** | Native Tab 7 hardcoded strings | **Done** |
| **4.3** | Visual Auto-Trigger OSD | **Done** |
| **4.4** | Display Calibration v2.1 OSD | **Done** |
| **4.5** | BG FTP & Wi-Fi status strings | **Done** |
| **4.6** | Companion apps (`desktop/`, `macos/`) | **Skipped** (out of scope per user) |
| **4.7** | Build, test & camera validation | **Waiting for physical validation** (host + CI ARMv7 checks passed) |

**Code commits on `origin/i18n-phase-4`:** `3555c7e` (plan), `162babe` (Batches 4.2–4.5: 7 files, `+217 / -48` lines), `ad90a66` (handoff status).

---

## Completed Work

### Batch 4.1 — Audit & Policy Lock
- Confirmed shared Latin4 atlas (`src/core/a7r3_draw_latin4.h`) already covers all 96 needed glyphs (`U+0020–U+007E` + `U+00B1`). No atlas regeneration required.
- Key finding: `src/modules/a7r3_display_cal.c` in v2.1 no longer had Phase 3 `a7r3_l4_*` / `a7r3_i18n` hooks, while `MSG_DCAL_TITLE..MSG_DCAL_HINT` (9 IDs) were still present in `src/core/a7r3_i18n_table.h`.
- Policy locked:
  - Keep existing inline `A7R3_TR(zh, en)` in `a7r3_ftp_sync.c` and `a7r3_native_tab7.c`.
  - Add the 8 new Display Cal v2.1 Page 2 labels via `tools/i18n/*.json` + `tools/gen_i18n.py`.
  - Keep all `A7R3_LANG_ZH` bitmap rendering paths untouched.

### Batch 4.2 — Native Tab 7 Hardcoded Strings (`src/modules/a7r3_native_tab7.c`)
- Localized Display Cal final preset (`"天文红屏"`) with `A7R3_TR("天文红屏", "Astro Red Screen")` (confirmed literal monochrome red astrophotography night-vision mode in `a7r3_display_cal.c`).
- Added parallel English option arrays for Visual Auto-Trigger switched by `a7r3_i18n_get_lang() == A7R3_LANG_EN`:
  - Mode: `"Off"`, `"Lightning / Fireworks"`, `"Motion (beta)"`
  - Sensitivity: `"Low (Anti-false)"`, `"Medium (Rec.)"`, `"High (Subtle)"`
  - Zone: `"Full Frame"`, `"Center 50% (Edge-safe)"`
- Verified via CJK scan that no unwrapped user-visible Chinese literal remains in `a7r3_native_tab7.c`.

### Batch 4.3 — Visual Auto-Trigger OSD (`src/modules/a7r3_vis_trig.c`)
- Added `pill_draw_l4()` using `g_a7r3_l4_body_13r` (baseline centered in 30 px pill).
- Added `A7R3_LANG_EN` rendering path across all 4 `render_pill()` states while leaving `A7R3_LANG_ZH` bitmaps untouched.
- Measured exact rendered widths against `PILL_MAX_W = 248`:
  - `Captured #99`: 131 px (ZH: 146 px)
  - `Preparing...`: 123 px (ZH: 134 px)
  - `Switch to MF`: 122 px (ZH: 244 px)
  - `Lightning High #99`: 171 px / 193 px with tripod (ZH: 170 / 192 px)
  - `Motion High #99`: 179 px with tripod

### Batch 4.4 — Display Calibration v2.1 OSD (`src/modules/a7r3_display_cal.c`, `tools/i18n/*.json`, `src/core/a7r3_i18n_table.h`)
- Added 8 new Page 2 IDs to `tools/i18n/zh_CN.json` and `tools/i18n/en_US.json` and regenerated `src/core/a7r3_i18n_table.h` via `tools/gen_i18n.py`:
  - `MSG_DCAL_GAMMA` (`Gamma`), `MSG_DCAL_CONTRAST` (`Contrast`), `MSG_DCAL_BRIGHT` (`Brightness`), `MSG_DCAL_BLACK` (`Black`), `MSG_DCAL_WHITE` (`White`), `MSG_DCAL_RGAMMA` (`R Gamma`), `MSG_DCAL_GGAMMA` (`G Gamma`), `MSG_DCAL_BGAMMA` (`B Gamma`).
- Wired `a7r3_l4_*` EN rendering in `render_and_present()` for:
  - Header title (`g_a7r3_l4_title_15b`, `"Display Cal"` = 74 px)
  - All 15 row labels via `k_row_msg_ids[]` (`g_a7r3_l4_body_13r`, widest `"Color Temp"` = 63 px vs 110 px available)
  - Centered footer hint (`g_a7r3_l4_ui_11s`, `"OK Set  Fn Orig  MENU Exit"` = 122 px in 168 px)

### Batch 4.5 — Background FTP & Wi-Fi Strings (`src/modules/a7r3_ftp_sync.c`)
- Audited all 38 `A7R3_TR(zh, en)` sites. Wording is consistent and concise (longest EN string: `"Idle (new only)"`, 15 chars).
- **Fixed runtime language-switch bug:** lines 1433–1434 and 1450 previously compared `g_ftp_state` against `A7R3_TR(...)` via `f_streq()`. If the user toggled language while in `"失败待重试"` / `"Wi-Fi未就绪"` (or EN equivalents), `is_err` silently turned false and cleared the red status dot. Replaced with a language-independent check matching both ZH and EN error strings and reused `is_err` for the status dot.

---

## Verification Results (2026-12-29)

All automated host and ARMv7 compile-only checks passed with zero errors and zero warnings:

- `python3 tools/gen_i18n.py --check` — **OK**
- `python3 -m unittest discover -s tests -v` — **19 / 19 OK**
- `python3 tools/build_addon.py --list-features` — **OK**
- `tests/test_i18n.c` (`clang -std=c11 -Wall -Wextra -Werror`) — **ALL HOST I18N C TESTS PASSED**
- `tests/test_draw_latin4.c` (`clang -std=c11 -Wall -Wextra -Werror`) — **ALL LATIN4 HOST TESTS PASSED (653 checks)**
- ARMv7 compile-only (`clang --target=arm-linux-gnueabi -march=armv7-a -mfloat-abi=soft -fPIC -O2 -ffreestanding -fno-builtin -fno-exceptions -fno-unwind-tables -fno-asynchronous-unwind-tables -fvisibility=hidden -Wall -Wextra`):
  - `src/core/a7r3_i18n.c` — **OK**
  - `src/modules/a7r3_display_cal.c` — **OK**
  - `src/modules/a7r3_vis_trig.c` — **OK**
  - `src/modules/a7r3_ftp_sync.c` — **OK**
  - `src/modules/a7r3_native_tab7.c` — **OK**

- `a7r3_i18n.arm.o` ELF check (`llvm-readelf` + `llvm-size`) — **PASS** (`0` undefined symbols, `.bss = 4` bytes)
- `python3 tools/ci_compile_modules.py` — **17 / 17 PASS** across `full`, `photo`, `video`, and `lite` profiles (**zero watchlist hits**)

---

## Handoff — Waiting for Physical Validation

1. **All Phase 4 code changes are committed and pushed** on `origin/i18n-phase-4` (`ad90a66` + this handoff update).
2. **Build `PLUGIN.SO` locally** (requires extracted A7R III v3.10 `/lib` directory via `A7R3_FW_LIB_DIR` or `.env.local`; not present in this VM):
   ```bash
   python3 tools/build_addon.py --profile full --lang zh --fw-lib-dir <path-to-fw-lib>
   ```
   (Adjust `--profile` / `--features` if building without the private `ptp_raw` ABI header.)
3. **Physical camera checklist (A7R III v3.10):**
   - **Tab 7 (ZH ↔ EN):** `Astro Red Screen`, Visual Auto-Trigger options (Mode/Sensitivity/Zone), LAEA5 AF+, Pixel Bin 10MP, Version card, BG FTP & Wi-Fi, Display Cal v2.1.
   - **Visual Auto-Trigger pill:** `Preparing...`, `Switch to MF`, active `Lightning`/`Motion` + `Low`/`Med`/`High` (+ tripod icon if steady), and `Captured #NN` — confirm no clipping.
   - **Display Cal v2.1 sidebar:** header (`Display Cal`), Page 1 (7 rows) & Page 2 (8 gamma/tone rows) clear of slider values, centered footer hint (`OK Set  Fn Orig  MENU Exit`).
   - **FTP HUD:** in error state (`Retry` / `No Wi-Fi` or ZH equivalent), toggle language and verify the red status dot stays red.
4. **Next steps:**
   1. Physical validation on A7R III v3.10 (checklist above).
   2. Merge latest upstream release (`v3.6.1` at `a4ef490` — touch/gesture/playback changes, zero file overlap with Phase 4).
   3. Another final physical validation on-camera after the merge.
   4. Record results in a validation note under `docs/` and open the PR from `i18n-phase-4` to upstream `main`.

> Batch 4.6 (`desktop/` Preview 0.1.8 and `macos/` Swift app) is intentionally skipped / out of scope.
