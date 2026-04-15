---
tags:
  - class
  - PixhawkController
  - core_control
  - ROS2-node
  - MAVLink
  - Pixhawk
type: class
---

# PixhawkController

> [!info] Package & Location
> **Package:** `core_control.core_control`
> **File:** `core_control/core_control/pixhawk_controller.py`

## Purpose

MAVLink interface to the Pixhawk flight controller. Provides real-time GPS, heading, RC channel, and flight mode data to other ROS2 nodes, and accepts PWM commands to override RC channels on the Pixhawk.

## ROS2 Node

- **Node name:** `"pixhawk_controller"`

## Published Topics

| Topic         | Message Type | Description                            |
| ------------- | ------------ | -------------------------------------- |
| `pixhawk`     | `Pixhawk`    | Full Pixhawk telemetry (GPS, mode, etc.)|
| `heading_deg` | `Float64`    | Compass heading in degrees              |
| `rc5`         | `Float64`    | RC channel 5 value                      |
| `rc6`         | `Float64`    | RC channel 6 value                      |
| `pxmode`      | `String`     | Current Pixhawk flight mode             |

## Subscribed Topics

| Topic  | Message Type | Description                        |
| ------ | ------------ | ---------------------------------- |
| `pwm`  | `Pwm`        | PWM commands to send to Pixhawk    |

## Public Methods

### `request_pixhawk() -> Pixhawk`

Reads the latest MAVLink data and returns a populated `Pixhawk` message. Called at the node's loop rate to keep telemetry current.

### `_px_rc_val(channel) -> int`

Reads the raw RC value for a given MAVLink channel from the Pixhawk.

### `_get_pwm() -> dict`

Retrieves the current PWM output map from the Pixhawk (all channels).

### `_px_set_mode(mode) -> bool`

Commands the Pixhawk to switch flight mode (e.g., `AUTO`, `MANUAL`). Returns `True` on success.

### `set_rc_channel_pwm(channel, pwm_value) -> bool`

Overrides an RC channel to a specific PWM value via MAVLink `RC_CHANNELS_OVERRIDE`. This is the primary mechanism for autonomous control.

| Parameter   | Type  | Description                        |
| ----------- | ----- | ---------------------------------- |
| `channel`   | `int` | MAVLink RC channel (1-based)       |
| `pwm_value` | `int` | PWM pulse width (1100–1900µs)      |

### `main()`

Main loop — reads Pixhawk telemetry, publishes topics, and processes incoming PWM commands.

## Data Flow

```
Pixhawk ──MAVLink──► PixhawkController ──ROS2──► pixhawk, heading_deg, rc5, rc6, pxmode
                                            ◄──ROS2── pwm ──► RC_CHANNELS_OVERRIDE ──► Pixhawk
```

## Related Notes

- [[PWMController]] — Sends `pwm` commands that this node forwards to Pixhawk
- [[MovementController]] — Consumes `pixhawk`, `rc5`, `rc6` from this node
- [[ESPController]] — Alternative sensor source (heading, kill switch)
- [[MotorController]] — Consumes `pwm` feedback