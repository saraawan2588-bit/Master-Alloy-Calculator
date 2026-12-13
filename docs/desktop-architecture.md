# Repository and application architecture

## Product identity

The user-facing product name is **Master Alloy Calculator**. The GitHub
repository is **Master-Alloy-Calculator**. Existing technical identifiers such
as `M-Alloy-CAL.exe`, the installer filename, and the Inno Setup AppId are
retained in this refinement to avoid unnecessary packaging and upgrade risk.

## Application entry points

- Web interface: `app.py` (Streamlit), deployed at
  https://m-alloy-cal.streamlit.app/
- Windows desktop interface: `desktop/` (PySide6)
- Shared calculation engine: root-level `calculator.py`
- Alloy reference data: `data/`
- Desktop packaging: `packaging/` (PyInstaller and Inno Setup)

Both interfaces should use the same tested calculation functions. Do not
duplicate or reimplement the mass-balance equations in the UI layers.

## Branch and release strategy

The default `main` branch is the stable integration branch. Repository
maintenance, branding, documentation, and desktop improvements should be
developed on focused feature branches and submitted through pull requests
targeting `main`. Do not push routine development commits directly to `main`.

The existing `desktop-conversion` branch is retained as development history.
The desktop application is already represented in the current repository
structure; it is not a separate replacement for the Streamlit application.

## Build and validation

1. Run calculation-engine tests independently of either UI:
   `python -m unittest discover -s tests -v`.
2. Compile the Python sources:
   `python -m compileall -q calculator.py desktop reporting.py tests`.
3. Build the desktop executable on a Windows runner with the committed
   PyInstaller specification.
4. Build the installer with Inno Setup 6.
5. Perform clean-machine installation, launch, offline operation, and uninstall
   checks before publishing a production release.

## Scientific-data caution

The current starter alloy records are not independently verified against every
applicable current ASTM or customer specification. Preserve the in-app and
documentation warnings. Do not imply that the data or calculated charge is
standards-certified or production-approved.
