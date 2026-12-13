# FreeCAD_Plant_CI

Public, standalone FreeCAD CI for **publicly shareable** test cases only. Private FreeCAD_Plant code, manufacturer-derived CAD assets, Google Drive assets, and credentials must never be copied or fetched into this public repository or its jobs.

## Verified 2026-12-13

- Ubuntu 22.04 distribution FreeCAD **0.19.2**: create a 10 × 20 × 30 mm box, check 6000 mm³ volume, save FCStd, close, reopen, and re-check volume — **PASS** ([run 49083559449](https://github.com/kashiwagi700-dev/FreeCAD_Plant_CI/actions/runs/49083559449)).
- Official **FreeCAD 1.1.3 Linux x86_64 AppImage**: download from the official FreeCAD release, verify SHA256, extract, run the same headless save/reopen smoke — **PASS** ([run 49083684886](https://github.com/kashiwagi700-dev/FreeCAD_Plant_CI/actions/runs/49083684886)). Log markers: `FREECAD_CI_SAVE_REOPEN_PASS`, `FREECAD_CI_SMOKE_PASS`.

These results do **not** verify Plant Studio's private code, Windows GUI, manufacturer FCStd files, piping/Port behavior, or the 69-feature acceptance matrix.

## Workflows

- `.github/workflows/freecad-smoke.yml`: Ubuntu distro FreeCAD smoke.
- `.github/workflows/freecad-113.yml`: official FreeCAD 1.1.3 AppImage smoke.
- `tests/smoke.FCMacro`: standalone sample.

## Next

Add isolated public fitting geometry, dimensional, Port metadata, and FCStd save/reopen checks; preserve the private project's separate approval and GUI acceptance process. No Codex or Copilot is used in this workflow.

Handoff: [Issue #1](https://github.com/kashiwagi700-dev/FreeCAD_Plant_CI/issues/1).
