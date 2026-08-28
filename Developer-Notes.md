# Developer Notes

## Entry Point

```text
lakeshore_gui.py
```

This file starts the application by calling:

```python
lakeshore.app.run()
```

## Package Layout

```text
lakeshore/
    app.py
    config.py
    hardware/
    data/
    automation/
    remote/
    ui/
```

## Hardware Layer

```text
lakeshore/hardware/serial_link.py
lakeshore/hardware/parsing.py
lakeshore/hardware/controller.py
```

Responsibilities:

- Serial port opening and low-level read/write.
- Lake Shore command strings.
- Parsing raw replies into numbers.
- Returning `StatusReading` objects to the UI.

The hardware layer should not import Qt, matplotlib, or UI modules.

## Data Layer

```text
lakeshore/data/history.py
lakeshore/data/logger.py
```

Responsibilities:

- Keep a rolling history for plots.
- Write CSV logs.

## Automation Layer

```text
lakeshore/automation/sequence.py
lakeshore/automation/stability.py
lakeshore/automation/engine.py
```

Responsibilities:

- Build setpoint lists.
- Check stability.
- Drive sequence state.
- Emit requested setpoints and sequence events.

The automation engine does not talk directly to the serial instrument. It asks the main window to apply setpoints.

## Remote Layer

```text
lakeshore/remote/protocol.py
lakeshore/remote/server.py
```

Responsibilities:

- Decode newline-delimited JSON commands.
- Encode JSON events.
- Run a local TCP server using Qt networking.

Default remote endpoint:

```text
127.0.0.1:8765
```

## UI Layer

```text
lakeshore/ui/main_window.py
lakeshore/ui/panels.py
lakeshore/ui/dialogs.py
lakeshore/ui/automation_panel.py
lakeshore/ui/plots.py
lakeshore/ui/theme.py
lakeshore/ui/formatting.py
```

Responsibilities:

- Build the PyQt5 interface.
- Connect panel signals to app actions.
- Poll the instrument every second.
- Update status, plots, logging, automation, and remote control.

## Polling

Polling interval:

```python
POLL_INTERVAL_MS = 1000
```

Defined in:

```text
lakeshore/config.py
```

The current app polls on the GUI thread. A stalled serial read can block the GUI until the serial timeout expires.

## Safety Limits

Setpoint limits are configured in:

```text
lakeshore/config.py
```

Important values:

```python
MIN_SETPOINT_K = 0.0
MAX_SETPOINT_K = 330.0
RUNAWAY_MARGIN_K = 10.0
```

Every automation setpoint is checked against these limits.

## Build Spec

```text
lakeshore_gui.spec
```

This file is part of the source repository. It contains PyInstaller hidden imports and exclusions needed for a clean build.

Build command:

```powershell
python -m PyInstaller lakeshore_gui.spec --clean --noconfirm --workpath build_release --distpath release
```

## Git Ignore Policy

Commit:

```text
source code
README.md
wiki/
lakeshore_gui.spec
.gitignore
```

Do not commit:

```text
virtual environments
build folders
release folders
compiled Python files
temperature logs
editor settings
```

## Suggested Future Improvements

- Move serial polling to a worker thread.
- Add automated tests for parsing and automation sequencing.
- Add a fake serial backend for offline testing.
- Add code signing for Windows releases.
- Add version display inside the app.
