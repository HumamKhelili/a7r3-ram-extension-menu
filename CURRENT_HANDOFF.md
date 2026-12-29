# Current Project Handoff

**Date:** 2026-12-29
**Repository:** HumamKhelili/a7r3-ram-extension-menu
**Branch:** integration/phase3-localization-baseline (branched from `docs/i18n-phase3-roadmap-v34`)
**Last verified commit:** a2f32b470acf3fa07e403ebf65b6feb68b39d238

## Current Git State

Branch: `integration/phase3-localization-baseline`

Base commit (`docs/i18n-phase3-roadmap-v34`, untouched):
`a2f32b470acf3fa07e403ebf65b6feb68b39d238` (`docs: record Phase 2 acceptance and Phase 3 handoff`)

Uncommitted Phase 3 working-tree updates (no commit or push performed):
- **Shared Latin4 renderer & atlas (new, untracked):**
  - `src/core/a7r3_draw_latin4.h`
  - `src/core/a7r3_draw_latin4.c`
  - `src/core/a7r3_latin4_font.h`
  - `tools/gen_latin4_atlas.py`
  - `tests/test_draw_latin4.c`
  - Registered in `tools/build_addon.py` and `tools/features_manifest.json`
- **i18n catalogs & table:**
  - `tools/i18n/en_US.json` and `tools/i18n/zh_CN.json` (updated with Phase 3 keys, including `MSG_WB_BX_ERR` and 11 `MSG_LV_*` keys)
  - `src/core/a7r3_i18n_table.h` (regenerated; `gen_i18n.py --check` passing)
- **All 5 OSD modules migrated in working tree:**
  - `src/modules/a7r3_display_cal.c`
  - `src/modules/a7r3_lut_view.c` (runtime EN/ZH switching via shared Latin4 atlas, preserving dynamic LUT-name sanitization; `a7r3_lut_view_font_en.h` remains dormant/unwired)
  - `src/modules/a7r3_focus_bracket_view.c`
  - `src/modules/a7r3_radial_menu.c`
  - `src/modules/a7r3_wb_ext.c` (sidebar panel, live HUD, sampling box overlay, `WB-043` `15000K` HUD fix, and `g_ovl_flash_rc` / `MSG_WB_BX_ERR` distinction)
- **Phase 3 docs:**
  - `docs/PHASE3_TRANSLATION_INVENTORY.md`
  - `docs/PHASE3_BRANCH_RECONCILIATION.md`
  - `docs/PHASE3_ENGLISH_TERMINOLOGY_AND_LAYOUT_SPEC.md` (provisionally approved `2026-12-28`)
  - `docs/i18n_phase3_physical_validation_2026-12-29.md` (Phase 3 build, deployment & smoke test observations)
  - `CURRENT_HANDOFF.md`
- **TEMPORARY (DO NOT COMMIT / MUST DELETE LATER):** `tools/i18n/SourceSansPro-*.otf` (12 local Adobe Source Sans Pro font files staged for atlas generation)

Important branch divergence note: `origin/main` (`a155242`) sits on the pre-v3.3 line
(with `feat/english-localization` merged at `3af752f` and docs PR #4) and does **not**
contain v3.4 or runtime i18n. See `docs/PHASE3_BRANCH_RECONCILIATION.md`.

The authoritative Phase 2 build audit is:
`docs/I18N_PHASE2_BUILD_AUDIT_2026-12-27.md`

The authoritative physical validation record is:
`docs/i18n_phase2_physical_validation_2026-12-27.md`

The two older audit drafts were superseded and removed.

## Phase Status

- Phase 0: baseline and source classification recorded.
- Phase 1: runtime i18n engine and catalogs implemented;
  recorded CI and ARMv7 object checks passed.
- Phase 2: native TextSprite localization implemented and
  ACCEPTED by the maintainer on 2026-12-27. The build, physical
  deployment, language switch and menu rendering met the project's
  acceptance objective. Remaining localization polish is deferred
  to Phase 3.
- Phase 3: built, deployed (`full_no_ptp_raw` with `--with-lut`), and smoke-tested
  on physical ILCE-7RM3 (`37113_08.2019110603`) on `2026-12-29`.
  - Generator checks (`gen_i18n.py --check`, `gen_latin4_atlas.py --check`) and
    host C tests (`test_i18n.c`, `test_draw_latin4.c` — 653 checks) all passed.
  - All 4 buildable `.so` variants built cleanly:
    `full_no_ptp_raw` (`923,624 B`), `photo_no_ptp_raw` (`862,368 B`),
    `video` (`662,404 B`), `lite` (`570,900 B`).
  - All 5 OSD module families are migrated in the working tree.
  - Open findings from the `2026-12-29` camera smoke test (see
    `docs/i18n_phase3_physical_validation_2026-12-29.md`):
    1. Small WB status card is **persistent** with no way to close it.
    2. Enabling live-view waveforms + WB menu together caused UI glitches and
       brief stalls when pressing `MENU` to return to live view; disabling
       live-view luma + waveform improved smoothness, though still not as smooth
       as stock.
    3. Quick pass saw no remaining Chinese strings; some English labels in Tab 7
       are awkwardly shortened despite available room (e.g. `DISP Enh.`).
  - Not yet final Phase 3 acceptance (ELF regression diff, `zh_CN` switching
    check, LCD/EVF edge checks, and fixes above are still pending).
  - Uncommitted follow-up (`2026-12-29`):
    - Moved `Language / 语言` (`PROC_ID_EXT_UI_LANG`) from `Save & Reset` row 4
      (`g_grp_cfg_nodes[3]`) to **Tab 7 Page 3 row 6** (`g_p3_nodes[5]`,
      directly below `USB RAW Out`).
    - Updated 11 English strings in `tools/i18n/en_US.json` and
      `src/core/a7r3_i18n_table.h` (see
      `docs/i18n_phase3_physical_validation_2026-12-29.md` Section 6); verified
      in sync with `gen_i18n.py --check`.
    - Not yet rebuilt or re-tested on camera.
- Phase 4: deferred.

## Authoritative Phase 2 Evidence

- docs/I18N_PHASE2_BUILD_AUDIT_2026-12-27.md
- docs/i18n_phase2_physical_validation_2026-12-27.md
- docs/i18n_implementation_journal.md

The custom full_no_ptp_raw artifact was physically deployed on
ILCE-7RM3 firmware build 37113_08.2019110603.

Battery removal cleared the RAM extension. The ordinary power-off/on
observation must not be interpreted as proof of persistent installation.

## Phase 2 Maintainer Acceptance — 2026-12-27

**Decision: ACCEPTED.**

The maintainer accepts Phase 2 based on the following demonstrated
results:

- The intended build completed successfully.
- The custom `full_no_ptp_raw` artifact deployed smoothly to the
  physical ILCE-7RM3.
- The language switch worked as expected.
- The extension menus rendered correctly.
- Battery removal cleared the RAM-resident extension as expected.

Remaining Chinese bitmap strings, rendering polish and abbreviated
English labels are non-blocking follow-up work assigned to Phase 3.

This acceptance does not reclassify custom `full_no_ptp_raw` or
`photo_no_ptp_raw` artifacts as official `full` or `photo` builds.
It also does not claim that every LCD/EVF edge case or every
persistence/reset scenario was independently tested.
## Phase 3 Technical Direction

Implement one shared packed-alpha Latin renderer and atlas.

Preserve existing Chinese bitmap rendering.

The five target module families are:

1. Display calibration
2. Live LUT view
3. Focus bracket sidebar
4. Radial menu
5. White-balance extension, including its panel, live HUD and sampling overlay

Existing module-specific CJK font generators are not the shared renderer.

The first atlas repertoire should remain the audited printable ASCII
range (`U+0020`–`U+007E`) plus `U+00B1` (`±`).

### Phase 3 Decisions Recorded — 2026-12-28

1. **English wording:** Use the recommended wording from
   `docs/PHASE3_ENGLISH_TERMINOLOGY_AND_LAYOUT_SPEC.md` as the initial baseline.
   After implementation, the maintainer will review the full English UI and create
   a consolidated list of necessary fixes.
2. **Latin font source:** Use **Adobe Source Sans Pro** locally from this Windows
   laptop. The 12 `SourceSansPro-*.otf` files are temporarily staged in:
   `tools/i18n/`
   Primary candidate SHA-256 hashes (`Regular`, `Semibold`, `Bold`) are recorded in
   `docs/PHASE3_ENGLISH_TERMINOLOGY_AND_LAYOUT_SPEC.md` Section 8.
3. **Mandatory cleanup reminder:** Do **NOT** commit any `tools/i18n/SourceSansPro-*.otf`
   files. They are temporary and **must be deleted** from `tools/i18n/` once the
   shared Latin atlas header has been generated and verified.

## Immediate Next Steps

1. Add a close/toggle path (or auto-hide option) for the persistent small WB
   status card.
2. Investigate UI glitches / `MENU`-return stutter when live-view waveforms and
   the WB menu are active together (and general overhead vs. stock).
3. Review and expand awkwardly shortened English strings in Tab 7 (e.g.
   `DISP Enh.`) along with the rest of the maintainer UI review list.
4. Run the ELF section/symbol regression audit comparing Phase 3 `.so` builds
   against the accepted Phase 2 baseline.
5. **Delete temporary `tools/i18n/SourceSansPro-*.otf` files** once atlas
   generation and verification are finalized (do NOT commit them).
6. Reconcile the `origin/main` divergence before any merge to `main` (see
   `docs/PHASE3_BRANCH_RECONCILIATION.md`).

## Safety and Validation Boundaries

No firmware modifications, persistent loader installation, experimental
camera filesystem writes or kernel-module writes are authorized by
this handoff.

Do not claim physical-camera validation without direct hardware evidence.
Do not treat host tests, ARMv7 compile diagnostics or ELF audits as
physical-camera validation.
