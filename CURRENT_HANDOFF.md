# Current Project Handoff

**Date:** 2026-12-27
**Repository:** HumamKhelili/a7r3-ram-extension-menu
**Branch:** docs/i18n-phase3-roadmap-v34
**Last verified commit:** 377aa1f2308bf06198953e1c9061ca38997e07eb

## Current Git State

Branch: `docs/i18n-phase3-roadmap-v34`

Last verified commit:
`377aa1f2308bf06198953e1c9061ca38997e07eb`

Three tracked documentation files are modified:

- docs/i18n_implementation_journal.md
- docs/i18n_phase2_physical_validation_2026-12-27.md
- docs/i18n_phase3_roadmap.md

Two new documents are untracked:

- CURRENT_HANDOFF.md
- docs/LOCALIZATION_I18N_PLAN.md

The authoritative Phase 2 build audit is:
`docs/I18N_PHASE2_BUILD_AUDIT_2026-12-27.md`

The authoritative physical validation record is:
`docs/i18n_phase2_physical_validation_2026-12-27.md`

The two older audit drafts were superseded and removed.

The five documentation files listed above are staged. No commit has been created yet.

## Phase Status

- Phase 0: baseline and source classification recorded.
- Phase 1: runtime i18n engine and catalogs implemented;
  recorded CI and ARMv7 object checks passed.
- Phase 2: native TextSprite localization implemented;
  four custom-profile artifacts audited and physical validation
  partially completed. Overall acceptance remains OPEN.
- Phase 3: design and source audit completed. Shared Latin atlas,
  renderer and English migration of custom OSD modules not implemented.
- Phase 4: deferred.

## Authoritative Phase 2 Evidence

- docs/I18N_PHASE2_BUILD_AUDIT_2026-12-27.md
- docs/i18n_phase2_physical_validation_2026-12-27.md
- docs/i18n_implementation_journal.md

The custom full_no_ptp_raw artifact was physically deployed on
ILCE-7RM3 firmware build 37113_08.2019110603.

Battery removal cleared the RAM extension. The ordinary power-off/on
observation must not be interpreted as proof of persistent installation.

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
range plus U+00B1. Font source, license and reproducibility must be
established before implementation.

## Immediate Next Steps

1. Reconcile Phase 2 and Phase 3 documentation.
2. Preserve and review LOCALIZATION_I18N_PLAN.md.
3. Verify the final documentation diff.
4. Commit documentation-only changes.
5. Begin Phase 3 only after the remaining Phase 2 acceptance decision.

## Safety and Validation Boundaries

No firmware modifications, persistent loader installation, experimental
camera filesystem writes or kernel-module writes are authorized by
this handoff.

Do not claim physical-camera validation without direct hardware evidence.
Do not treat host tests, ARMv7 compile diagnostics or ELF audits as
physical-camera validation.
