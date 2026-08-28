# Automation And Remote Control

The Automation panel can step through a temperature range and wait for the sample to settle at each setpoint.

## Automation Panel

Fields:

- **From** - first setpoint in K.
- **To** - final setpoint in K.
- **Step** - setpoint spacing in K.
- **Tolerance** - how close the Sample sensor must be to the target.
- **Advance** - how the sequence moves to the next point.
- **Dwell** - hold time when using fixed dwell mode.

Modes:

- **Wait for external 'next'** - after the temperature is reached, the GUI waits for external measurement software to send `next`.
- **Fixed dwell time** - after the temperature is reached, the GUI waits for the dwell time and then moves on automatically.

## When A Temperature Counts As Reached

A temperature is counted as reached only when:

- The Sample sensor is within `tolerance_k` of the setpoint.
- It stays there continuously for `stability_seconds`.
- The drift over that window is below `drift_limit_k_per_min`.

Defaults from `lakeshore/config.py`:

```python
DEFAULT_TOLERANCE_K = 0.05
DEFAULT_STABILITY_SECONDS = 30.0
DEFAULT_DRIFT_LIMIT_K_PER_MIN = 0.01
DEFAULT_MAX_WAIT_SECONDS = 600.0
DEFAULT_DWELL_SECONDS = 60.0
DEFAULT_HANDSHAKE_TIMEOUT_SECONDS = 1800.0
```

## Remote Control

Tick **Remote control** in the Automation panel to start the local TCP server.

Default address:

```text
127.0.0.1:8765
```

The server accepts newline-delimited JSON. Each command must be one JSON object followed by a newline.

## Remote Commands

Start a sequence:

```json
{"cmd":"start_sequence","start":10,"stop":300,"step":10,"advance_mode":"handshake"}
```

Move to the next setpoint after measurement:

```json
{"cmd":"next"}
```

Abort the current sequence:

```json
{"cmd":"abort","reason":"measurement failed"}
```

Get current sequence status:

```json
{"cmd":"status"}
```

Check connection:

```json
{"cmd":"ping"}
```

Optional `start_sequence` fields:

```json
{
  "cmd": "start_sequence",
  "start": 10,
  "stop": 300,
  "step": 10,
  "advance_mode": "handshake",
  "dwell_seconds": 60,
  "tolerance_k": 0.05,
  "stability_seconds": 30,
  "drift_limit_k_per_min": 0.01,
  "max_wait_seconds": 600,
  "handshake_timeout_seconds": 1800
}
```

`advance_mode` must be:

```text
handshake
timed
```

## Remote Events

The GUI sends events back to connected clients:

```json
{"event":"sequence_started","steps":30,"setpoints":[10.0,20.0],"advance_mode":"handshake","ts":"..."}
{"event":"setpoint_changed","index":0,"setpoint":10.0,"remaining":29,"ts":"..."}
{"event":"temperature_reached","index":0,"setpoint":10.0,"sample":9.998,"coldhead":9.950,"held_for_s":30.0,"drift_k_per_min":0.002,"ts":"..."}
{"event":"temperature_timeout","index":0,"setpoint":10.0,"sample":9.7,"coldhead":9.6,"waited_s":600.0,"ts":"..."}
{"event":"sequence_finished","completed":30,"ts":"..."}
{"event":"sequence_aborted","reason":"...","index":0,"setpoint":10.0,"ts":"..."}
{"event":"error","message":"...","ts":"..."}
```

## Python Automation Example

```python
import json
import socket


def send(stream, message):
    stream.write(json.dumps(message).encode("utf-8") + b"\n")
    stream.flush()


def run_my_measurement(temperature):
    print(f"Running measurement at {temperature:.3f} K")


sock = socket.create_connection(("127.0.0.1", 8765))
stream = sock.makefile("rwb")

send(stream, {
    "cmd": "start_sequence",
    "start": 10,
    "stop": 300,
    "step": 10,
    "advance_mode": "handshake",
})

for line in stream:
    message = json.loads(line)
    event = message.get("event")

    if event == "temperature_reached":
        run_my_measurement(message["sample"])
        send(stream, {"cmd": "next"})

    elif event == "temperature_timeout":
        print("Temperature did not settle:", message)
        send(stream, {"cmd": "next"})

    elif event in ("sequence_finished", "sequence_aborted"):
        print(message)
        break
```

## Safety Behavior

Automation aborts when:

- Serial communication is lost during polling.
- A sensor exceeds `MAX_SETPOINT_K + RUNAWAY_MARGIN_K`.
- Handshake mode waits longer than `handshake_timeout_seconds` for `next`.
- The user clicks Abort.
- A remote client sends `abort`.

The server binds to `127.0.0.1` by default, so it is only available on the same computer.
