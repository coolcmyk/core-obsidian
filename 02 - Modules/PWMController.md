---
tags:
  - class
  - PWMController
  - core_control
  - ROS2-node
  - MAVLink
  - PWM
type: class
---

# PWMController

> [!info] Package & Location
> **Package:** `core_control.core_control`
> **File:** `core_control/core_control/pwm_controller.py`

## Purpose

Sends PWM override commands to the Pixhawk via MAVLink RC_CHANNELS_OVERRIDE messages. Acts as a safety gate — only overrides RC channels when the Pixhawk is in AUTO mode; sends zero/disabled overrides in MANUAL mode to allow operator control.

## ROS2 Node

- **Node name:** `"PWM"`

## Published Topics

| Topic                    | Message Type | Description                           |
| ------------------------ | ------------ | ------------------------------------- |
| `RC_CHANNELS_OVERRIDE`   | MAVLink      | RC channel PWM overrides to Pixhawk   |

## Subscribed Topics

| Topic     | Message Type | Description                       |
| --------- | ------------ | --------------------------------- |
| `pxmode`  | `String`     | Current Pixhawk flight mode        |
| `pwm`     | `Pwm`        | PWM values to forward to Pixhawk  |

## Key Behavior

### AUTO Mode
When `pxmode` is `"AUTO"`, the controller:
1. Reads the latest `pwm` message
2. Sends `RC_CHANNELS_OVERRIDE` with the specified PWM values
3. This gives autonomous control of the vessel

### MANUAL Mode
When `pxmode` is anything other than `"AUTO"`:
1. Sends zeros (or disables overrides) on all RC channels
2. This returns control to the RC transmitter operator

### Rationale

This safety mechanism prevents autonomous PWM commands from overriding manual control when the operator switches to MANUAL mode. The [[PixhawkController]] publishes `pxmode`, ensuring mode changes propagate instantly.

## Data Flow

```
MovementController ──► MotorController ──► pwm ──► PWMController ──► RC_CHANNELS_OVERRIDE ──► Pixhawk
                                                        ▲
PixhawkController ──► pxmode ──────────────────────────┘ (gate: only forward in AUTO)
```

## Related Notes

- [[PixhawkController]] — Publishes `pxmode` and receives MAVLink commands
- [[MotorController]] — Publishes `pwm` messages consumed here
- [[Motor]] — Provides PWM computation logic
- [[MovementController]] — Upstream source of control efforts