# Lake Shore 335 Temperature Controller GUI Wiki

This wiki documents how to install, run, release, troubleshoot, and automate the Lake Shore Temperature Controller GUI.

## Pages

- [User Guide](https://github.com/shubham-farswan/Lakeshore-GUI/wiki/User-Guide) - how to run the app, connect the controller, change settings, and log data.
- [Automation and Remote Control](https://github.com/shubham-farswan/Lakeshore-GUI/wiki/Automation-and-Remote-Control) - how to run setpoint sequences and control the GUI from Python, MATLAB, LabVIEW, or another program.
- [Troubleshooting](https://github.com/shubham-farswan/Lakeshore-GUI/wiki/Troubleshooting) - common errors and what they usually mean.
- [Release Checklist](https://github.com/shubham-farswan/Lakeshore-GUI/wiki/Release-Checklist) - what to upload to GitHub and how to publish version 1.
- [Developer Notes](https://github.com/shubham-farswan/Lakeshore-GUI/wiki/Developer-Notes) - project structure, important files, and build notes.

## What The App Does

The application is a PyQt5 desktop GUI for the Lake Shore Model 335 temperature controller. It can:

- Detect available COM ports.
- Connect to the selected controller.
- Show live Sample and Cold Head temperatures.
- Display setpoint, PID, ramp, heater range, and heater output.
- Change setpoint, PID, ramp rate, and heater range.
- Plot both sensors live.
- Save a CSV temperature log.
- Run automated setpoint sequences.
- Expose a local TCP JSON interface for external measurement software.

## Important Safety Note

The automation and remote-control features can change the controller setpoint. Before using them on real hardware, check the limits in `lakeshore/config.py`, especially:

```python
MAX_SETPOINT_K = 330.0
MIN_SETPOINT_K = 0.0
RUNAWAY_MARGIN_K = 10.0
```

Set these values to limits that are safe for your cryostat and experiment.
