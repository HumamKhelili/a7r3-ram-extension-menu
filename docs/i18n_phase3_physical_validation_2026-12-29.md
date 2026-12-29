# Phase 3 Build, Deployment & Physical Validation — 2026-12-29

**Date:** 2026-12-29
**Branch:** `integration/phase3-localization-baseline` (uncommitted working tree on base commit `a2f32b470acf3fa07e403ebf65b6feb68b39d238`)
**Camera:** Sony ILCE-7RM3 (firmware build `37113_08.2019110603`)
**Deployed artifact:** `build/demo_native_tab7_full_no_ptp_raw.so` (`--with-lut`)
**Status:** Build-validated and quick physical-camera smoke test performed (not yet final Phase 3 acceptance; follow-up defects recorded below).

---

## 1. Pre-Build Generator Checks & Host Tests

- `python tools/gen_i18n.py` and `python tools/gen_i18n.py --check` -> **OK** (includes `MSG_WB_BX_ERR` and 11 new `MSG_LV_*` keys).
- `python tools/gen_latin4_atlas.py --check` -> **OK** (`16,363 B` estimated `.rodata` for 4 faces; `0` items over target budget).
- Host C tests compiled with LLVM `clang.exe -std=c11 -Wall -Wextra -Werror` (via VS `vcvars64.bat`):
  - `tests/test_i18n.c` -> `ALL HOST I18N C TESTS PASSED`
  - `tests/test_draw_latin4.c` -> `ALL LATIN4 HOST TESTS PASSED (653 checks)` (`15000K` in `num_13b` = `43 px` vs old `73 px`)

---

## 2. Built `.so` Artifacts (Measured on Disk)

| Artifact | Size (bytes) | SHA-256 | Notes |
| --- | ---: | --- | --- |
| `build/demo_native_tab7_full_no_ptp_raw.so` | `923,624` | `d8286d6d33ca794b2050340beff766d6cbb0bd5fab55eb9708f72f1cbb5b937a` | **Deployed & tested on camera** (custom profile without `ptp_raw`) |
| `build/demo_native_tab7_photo_no_ptp_raw.so` | `862,368` | `a2478c7b4f35c0bf3dfe892f7042a11d813ed8ed1574b855b9f9a97fc47c6e2b` | Built (custom profile without `ptp_raw`) |
| `build/demo_native_tab7_video.so` | `662,404` | `3eb66a6554947ca52de21ccab10410070a3e1ce4fdbaee5ea77aeb6b8f0c6763` | Built (`--profile video`) |
| `build/demo_native_tab7_lite.so` | `570,900` | `64852b97bd11b09e07d0434f3d793fad897f4b8859d203448aaa161e86923c16` | Built (`--profile lite`) |

*(An ELF section-by-section regression diff against the accepted Phase 2 baseline has not yet been recorded.)*

---

## 3. Physical Deployment Log Summary

Command:
```powershell
python tools/deploy_ram.py deploy --so build/demo_native_tab7_full_no_ptp_raw.so --with-lut
```

- First attempt aborted safely with `RuntimeError: MD5 mismatch for /tmp_bt/a7r3_fl4.ko` (transient USB transfer error).
- Second attempt succeeded cleanly:
  - Camera detected: `ILCE-7RM3 (build 37113_08.2019110603)`
  - `/tmp_bt/a7r3_looks.bin` uploaded (`38,832 bytes`)
  - `/tmp_bt/a7r3_fl4.ko` inserted (`46,304 bytes`) — 4-pipeline hooks installed
  - `dlopen(/tmp_bt/addon_ram.so) -> handle=0x2214ae38`
  - Ready signals printed from `/tmp_bt/addon.log`: `SDK_STAPLE_READY`, `LIRO_MENU_MODE`, `SDK_WIFI5G_READY`, `SDK_FB_READY`, `SDK_VID_READY`, `SDK_DCAL_READY`, `SDK_PF_INSTALL`, `SDK_RLCD60_READY`, `SDK_LUTVIEW_READY`, `SDK_FBVIEW_READY`, `SDK_LEXP_READY`, `SDK_EVDIAL_READY`, `SDK_DEXP_INSTALLED`.

---

## 4. Physical-Camera Observations (Maintainer Smoke Test)

1. **Persistent WB status card:** The small white-balance card (showing current WB and opening the WB side menu on tap) remains **persistent** on screen with no way to close/dismiss it.
2. **UI glitches / stutter with live-view waveforms + WB menu:** Enabling both live-view waveforms and the WB menu together caused UI glitches and brief stalls/freezes when pressing `MENU` to return to live view. Disabling live-view luma + waveform made the camera noticeably smoother, though still not as smooth as stock firmware.
3. **General localization check & wording polish:**
   - Everything else looked normal on a quick pass.
   - No remaining Chinese strings were spotted during the quick check.
   - Some English strings in the 7th menu tab are awkwardly abbreviated/shortened despite having room for fuller text (example noted: `DISP Enh.`).

---

## 5. Validation Boundaries (Not Yet Tested in Phase 3)

- Switching back to `zh_CN` and verifying preserved Chinese bitmap rendering.
- Dedicated per-surface verification of all 5 OSD module families on both LCD and EVF, including sampling overlay states and min/max numeric ranges.
- `A7R3EXT\CONFIG.CFG` language persistence, Reset All behavior, and full ELF section/symbol regression audit.
- Note: `full_no_ptp_raw` and `photo_no_ptp_raw` are custom feature builds without `ptp_raw`, not official `full`/`photo` profile builds.

---

## 6. Post-Smoke-Test Updates (Unbuilt)

### Menu Layout Update
- In `src/modules/a7r3_native_tab7.c`, moved `Language / 语言` (`PROC_ID_EXT_UI_LANG`, `g_p4_ui_lang_props`) from inside `Save & Reset` (`g_grp_cfg_nodes[3]`) to **Tab 7 Page 3, row 6** (`g_p3_nodes[5]`, directly below `USB RAW Out`).
- Updated `g_p3_nodes`/`g_p3_ptrs`/`g_page_nodes[2]` count from `5` to `6`, and `g_grp_cfg_nodes`/`g_grp_cfg_ptrs`/`g_grp_cfg_page` count from `4` to `3`.
- Not yet rebuilt into `.so` payloads or re-validated on-camera.

### English Wording Updates (`tools/i18n/en_US.json` & `src/core/a7r3_i18n_table.h`)

Updated and synced 11 English strings across `src/core/a7r3_i18n_table.h` and `tools/i18n/en_US.json`:

| Key | Previous EN | Updated EN |
| --- | --- | --- |
| `MSG_T7_062` | `Rel. + DRO` | `Relative + DRO` |
| `MSG_T7_099` | `Rel. Key` | `Key Release` |
| `MSG_T7_100` | `Rel. Stick` | `Release Stick` |
| `MSG_T7_309` | `DISP Enh.` | `Display Enhancements` |
| `MSG_T7_311` | `Shooting Enh.` | `Shooting Enhancements` |
| `MSG_T7_319` | `Flash Exp. Sim` | `Flash Exposure Simulation` |
| `MSG_T7_321` | `AWB Enh.` | `AWB Enhancements` |
| `MSG_T7_334` | `Mid G/M` | `Mixed G/M` |
| `MSG_T7_348` | `Cap. Ref Gain` | `Capture Ref Gain` |
| `MSG_T7_353` | `Flash R Bias` | `Flash Red Bias` |
| `MSG_T7_355` | `Flash B Bias` | `Flash Blue Bias` |

> **Follow-up note:** `MSG_WB_MID_GM` (WB sidebar) is still `Mid G/M`. Check `Flash Exposure Simulation`, `Display Enhancements`, and `Shooting Enhancements` for LCD clipping on-camera.
