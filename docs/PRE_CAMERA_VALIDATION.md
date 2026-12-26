# Pre-camera validation workflow

The GitHub Actions workflow at .github/workflows/i18n-precamera-validation.yml runs the checks that can be performed without the camera-specific firmware shared libraries.

## What the workflow checks

1. The committed translation header matches the two JSON catalogs (tools/gen_i18n.py --check).
2. Generator validation rejects duplicate JSON keys, catalog mismatches, malformed UTF-8, control characters, over-budget strings and invalid scan placeholders. It also verifies that ordinary UI strings can contain literal percent signs.
3. The feature manifest resolves full, photo, video and lite and references existing source files. The i18n source remains registered in both build paths.
4. Host C tests exercise the current i18n API, language bounds, fallback chain, plural selection, formatting, NUL termination and truncation.
5. The i18n core compiles to an ARMv7-A object with the repository's freestanding warning policy. The object is checked for undefined symbols and the expected 4-byte i18n language-state BSS.
6. The ARM object and size/symbol diagnostics are uploaded as a short-lived Actions artifact.

## What it deliberately does not claim

- It does not link the complete .so for full, photo, video or lite.
- It does not claim the four complete add-on profiles were built.
- It does not test the five Phase 3 OSD renderers; they have not been implemented yet.
- It does not validate Sony TextSprite glyph coverage, LCD/EVF layout, runtime redraw, camera stability or physical-camera behavior.

The full add-on link requires the ARM LLVM linker and the matching ILCE-7RM3 v3.10 runtime libraries (libc-2.11.2.so, libdl-2.11.2.so and libpthread-2.11.2.so) referenced by A7R3_FW_LIB_DIR. These are not in the repository. Do not upload extracted firmware libraries as public repository files just to make a hosted build pass. Run the four linked profiles locally once the authorized firmware extraction and toolchain are available.

A successful workflow run is therefore a **pre-camera host/static/ARM-object pass**, not a complete firmware link or camera validation.


## Latest verified run

- **Run:** [GitHub Actions #2 — SUCCESS](https://github.com/HumamKhelili/a7r3-ram-extension-menu/actions/runs/52008803541)
- **Commit:** `1d4a724e64e245170dc1d44ca5056acab330500e`
- **Results:** 13 Python tests passed; translation generator check passed; feature profile validation passed; host i18n C tests passed; ARMv7 i18n object compiled with zero named undefined symbols and 4-byte `.bss`.
- **Diagnostics:** [Download the ARMv7 object/symbol/size artifact](https://github.com/HumamKhelili/a7r3-ram-extension-menu/actions/runs/52008803541/artifacts/17935796360).

This is a pre-camera result only. It does not prove that the complete add-on links against the camera's v3.10 runtime libraries or that the code has run on the physical camera.
