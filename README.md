# FreeCAD_Plant_CI

Public, standalone FreeCAD runner experiments. This repository does **not** contain or fetch the private FreeCAD_Plant project, manufacturer CAD assets, or credentials.

The initial workflow installs the Ubuntu 22.04 distribution FreeCAD package and runs a minimal 10 × 20 × 30 mm box smoke test under a virtual display. It checks the shape volume (6000 mm³) and emits `FREECAD_CI_SMOKE_PASS`.

**Version caveat:** This initial test does **not** establish compatibility with the project's FreeCAD 1.1.3. A later workflow can pin and verify that version.

Run manually from **Actions → FreeCAD public smoke test → Run workflow**.
