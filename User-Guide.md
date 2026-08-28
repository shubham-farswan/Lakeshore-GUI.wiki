# User Guide

## Requirements

For source-code use:

- Python 3.9 or newer
- PyQt5
- pyserial
- matplotlib

Install dependencies:

```powershell
pip install PyQt5 pyserial matplotlib
```

For a released Windows package, users should only need to unzip the release package and run the executable.

## Run From Source

Open PowerShell in the project folder:

```powershell
D:\Development\Temperature Controller
```

Run:

```powershell
python lakeshore_gui.py
```

## Run The Released Windows App

Download the release zip from GitHub, extract it, then run:

```text
TemperatureController.exe
```

If Windows SmartScreen appears, click **More info** and then **Run anyway**. If the zip is blocked, right-click the zip, open **Properties**, tick **Unblock**, then extract again.

## Connect To The Controller

1. Connect the Lake Shore 335 to the PC using the serial/USB adapter.
2. Start the GUI.
3. Choose the correct COM port from the device panel.
4. Click the connect button.
5. The status panel should show the controller identity and live readings.

Serial settings used by the app:

```text
Baud rate: 57600
Data bits: 7
Parity: Odd
Stop bits: 1
Flow control: Off
Timeout: 3 seconds
```

## Change Controller Settings

After connection, use the control panel to change:

- Setpoint
- PID values
- Ramp enable/rate
- Heater range

Each dialog is prefilled from the current instrument value. If an operation fails, the app shows an error dialog.

## Temperature Logging

Use the Data Logging panel:

1. Tick **Save temperature profile**.
2. Choose a destination folder.
3. The app creates a CSV file named like:

```text
temperature_log_YYYY-MM-DD_HH-MM-SS.csv
```

The file is flushed after each poll, so data is preserved even if the app closes unexpectedly.

CSV columns:

```text
Timestamp
Date
Time
Elapsed_s
Sample_A_K
ColdHead_B_K
Setpoint_K
Heater_Output_percent
```

## Live Plotting

The app plots:

- Sample, input A
- Cold Head, input B

The plot keeps a minimum y-axis span so stable readings still display clearly.
