# Troubleshooting

## Git: fatal: not a git repository

Error:

```text
fatal: not a git repository (or any of the parent directories): .git
```

Meaning:

Git cannot find a valid repository. In this project, this happened because the `.git` folder existed but was empty.

Fix:

```powershell
git init
git status
git add .gitignore README.md lakeshore_gui.py lakeshore_gui.spec lakeshore wiki
git commit -m "Release version 1.0.0"
```

## Git Remote URL Mistake

Wrong:

```powershell
git remote add origin [https://github.com/shubham-farswan/Lakeshore-GUI](https://github.com/shubham-farswan/Lakeshore-GUI)
```

Correct:

```powershell
git remote add origin https://github.com/shubham-farswan/Lakeshore-GUI.git
```

If the wrong remote already exists:

```powershell
git remote remove origin
git remote add origin https://github.com/shubham-farswan/Lakeshore-GUI.git
```

## No COM Ports Shown

Possible causes:

- USB serial adapter is not connected.
- Driver is missing.
- Cable is power-only, not data-capable.
- Another program is already using the port.
- Device Manager assigned a different COM port.

Try:

1. Check Windows Device Manager.
2. Unplug and reconnect the adapter.
3. Close other serial tools.
4. Restart the GUI.

## Failed To Open Serial Port

Example:

```text
Failed to open serial port COM3: ...
```

Possible causes:

- Wrong COM port selected.
- Port is already open in another program.
- Driver problem.
- Insufficient permissions.

Fix:

- Close other software using the port.
- Reconnect the USB adapter.
- Choose the correct COM port.
- Restart the application.

## Failed To Identify Instrument

Example:

```text
Failed to identify instrument: No response for command: *IDN?
```

Possible causes:

- Wrong serial settings.
- Wrong COM port.
- Controller is powered off.
- Cable or adapter problem.
- Device is not a Lake Shore 335.

The app uses:

```text
57600 baud, 7 data bits, odd parity, 1 stop bit, no flow control
```

## Polling Error

Example:

```text
Polling error: Failed to get device status: ...
```

Meaning:

The app connected earlier, but a later status query failed.

Possible causes:

- Controller was disconnected.
- USB serial adapter reset.
- Instrument stopped replying.
- Serial timeout occurred.

The app aborts any running automation sequence if polling fails.

## No Response For Command

Example:

```text
No response for command: KRDG? A
```

Meaning:

The app sent a command but did not receive a line back before the 3 second timeout.

Try:

- Check the serial cable.
- Confirm the correct COM port.
- Power-cycle the controller.
- Confirm serial settings on the Lake Shore 335.

## Invalid JSON In Remote Control

Example event:

```json
{"event":"error","message":"invalid JSON: ..."}
```

Meaning:

The external program sent text that is not valid JSON.

Correct format:

```json
{"cmd":"ping"}
```

Also make sure every command ends with a newline.

## Unknown Remote Command

Example:

```json
{"event":"error","message":"unknown command 'start'; expected one of abort, next, ping, start_sequence, status"}
```

Use one of:

```text
start_sequence
next
abort
status
ping
```

## Sequence Missing Start, Stop, Or Step

Example:

```text
start_sequence is missing start, stop, step
```

Every remote sequence needs:

```json
{"cmd":"start_sequence","start":10,"stop":300,"step":10}
```

## Step Must Not Be Zero

Error:

```text
step must not be zero
```

Use a positive nonzero step:

```json
{"cmd":"start_sequence","start":10,"stop":300,"step":10}
```

The code automatically handles upward and downward sequences.

## Setpoint Outside Safety Range

Example:

```text
start temperature 400.0 K is outside the permitted 0.0-330.0 K range
```

Meaning:

The requested start or stop temperature is outside limits in `lakeshore/config.py`.

Check:

```python
MIN_SETPOINT_K = 0.0
MAX_SETPOINT_K = 330.0
```

## Sequence Already Running

Error:

```text
a sequence is already running
```

Stop or abort the current sequence before starting another one.

## Nothing Is Holding

Error:

```text
nothing is holding (state is stabilizing)
```

Meaning:

The external program sent `next` before the GUI reached the holding state.

Only send `next` after receiving:

```text
temperature_reached
temperature_timeout
```

## Remote Port Already In Use

Example:

```text
Could not listen on 127.0.0.1:8765
```

Possible causes:

- Another copy of the GUI is running.
- Another program is using port 8765.

Fix:

- Close the other program.
- Choose a different port in the Automation panel.

## PyInstaller Command Not Found

Error:

```text
No module named PyInstaller
```

Install it:

```powershell
pip install pyinstaller
```

Then rebuild:

```powershell
python -m PyInstaller lakeshore_gui.spec --clean --noconfirm --workpath build_release --distpath release
```

## Exe Opens Then Immediately Closes

Possible causes:

- Missing bundled dependency.
- Built from a bad Python environment.
- Antivirus quarantined part of the build.

Best fix:

Use a clean virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install PyQt5 pyserial matplotlib pyinstaller
.\.venv\Scripts\python.exe -m PyInstaller lakeshore_gui.spec --clean --noconfirm --workpath build_release --distpath release
```

## Windows SmartScreen Warning

Because the app is not code signed, Windows may show:

```text
Windows protected your PC
```

Use:

```text
More info > Run anyway
```

Or unblock the downloaded zip before extracting:

```text
Right-click zip > Properties > Unblock > OK
```
