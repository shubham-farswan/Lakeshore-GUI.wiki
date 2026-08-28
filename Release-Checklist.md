# Release Checklist

This page explains what goes into the GitHub repository and what goes into the GitHub Releases section.

## Files To Upload To GitHub Repository

Upload source code and documentation:

```text
.gitignore
README.md
lakeshore_gui.py
lakeshore_gui.spec
lakeshore/
wiki/
```

The `lakeshore_gui.spec` file should be included because it defines how PyInstaller builds the app.

## Files Not To Upload To Repository

Do not commit build output, local environments, editor files, or logs:

```text
.venv/
venv/
.vscode/
build/
build_release/
dist/
release/
__pycache__/
*.pyc
temperature_log_*.csv
```

These are already covered by `.gitignore`.

## First Git Setup

From the project folder:

```powershell
git init
git add .gitignore README.md lakeshore_gui.py lakeshore_gui.spec lakeshore wiki
git commit -m "Release version 1.0.0"
```

Connect to GitHub:

```powershell
git remote add origin https://github.com/shubham-farswan/Lakeshore-GUI.git
git branch -M main
git push -u origin main
```

If `origin` already exists and is wrong:

```powershell
git remote remove origin
git remote add origin https://github.com/shubham-farswan/Lakeshore-GUI.git
```

## Build Version 1

Recommended clean environment:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install PyQt5 pyserial matplotlib pyinstaller
.\.venv\Scripts\python.exe -m PyInstaller lakeshore_gui.spec --clean --noconfirm --workpath build_release --distpath release
```

If using your current Python environment:

```powershell
python -m PyInstaller lakeshore_gui.spec --clean --noconfirm --workpath build_release --distpath release
```

The current spec is a single-file PyInstaller build. On Windows, the expected output is:

```text
release/TemperatureController.exe
```

## Create The Release Package

Zip the built executable:

```text
TemperatureController.exe
```

Suggested zip name:

```text
TemperatureController-v1.0.0-windows.zip
```

If a later spec changes to a folder-style build, zip the whole folder instead:

```text
release/TemperatureController/
```

## Publish GitHub Release

On GitHub:

1. Open `https://github.com/shubham-farswan/Lakeshore-GUI`.
2. Click **Releases**.
3. Click **Draft a new release**.
4. Create a new tag: `v1.0.0`.
5. Release title: `Version 1.0.0`.
6. Add description: `First release of the Lake Shore 335 Temperature Controller GUI.`
7. Attach `TemperatureController-v1.0.0-windows.zip`.
8. Click **Publish release**.

## Suggested Release Notes

```markdown
# Version 1.0.0

First release of the Lake Shore 335 Temperature Controller GUI.

## Features

- COM port discovery.
- Connection to Lake Shore 335 over serial.
- Live Sample and Cold Head temperature display.
- Live plots.
- Setpoint, PID, ramp, and heater range controls.
- CSV temperature logging.
- Automated setpoint sequences.
- Local TCP JSON remote control for external measurement software.

## Notes

- Windows may show a SmartScreen warning because the app is not code signed.
- The executable should be tested with the real controller before experiment use.
```
