---
tags:
  - class
  - MotorController
  - core_control
  - ROS2-node
  - motor
  - PWM
type: class
---

# MotorController

> [!info] Package & Location
> **Package:** `core_control.core_control`
> **File:** `core_control/core_control/motor_controller.py`

## Purpose

Converts high-level yaw and speed effort values into raw PWM signals for both motors. Runs at 50 Hz and uses the [[Motor]] utility class to compute differential-drive PWM from effort inputs.

## ROS2 Node

- **Node name:** `"motor_controller"`
- **Loop rate:** 50 Hz

## Published Topics

| Topic          | Message Type | Description                          |
| -------------- | ------------ | ------------------------------------ |
| `pwm`          | `Pwm`        | PWM values for both motors           |
| `manual_yaw`   | `Float64`    | Manual yaw effort echo               |
| `manual_speed`  | `Float64`    | Manual speed effort echo             |

## Subscribed Topics

| Topic          | Message Type | Description                              |
| -------------- | ------------ | ---------------------------------------- |
| `yaw_effort`   | `Float64`    | Yaw control effort from PID/docking      |
| `speed_effort` | `Float64`    | Speed control effort from PID/docking    |
| `dsc`          | `Float64`    | Docking steering correction (from detection)|

## Control Flow

```
yaw_effort  ─┐
             ├──► MotorController ──► Motor.autonomous() ──► Pwm ──► PixhawkController
speed_effort─┤
dsc ─────────┘
```

The node operates at 50 Hz:
1. Reads latest `yaw_effort`, `speed_effort`, and `dsc` values
2. Calls [[Motor]]`.autonomous(yaw_effort, speed_effort)` to compute PWM
3. Publishes the resulting `Pwm` message

## Key Behavior

- Defaults to standby PWM (`1500`) when no effort is received
- The `dsc` (docking steering correction) can override or augment yaw effort during docking
- Echoes `manual_yaw` and `manual_speed` for diagnostic purposes

## Related Notes

- [[Motor]] — Utility class that performs the effort→PWM conversion
- [[MovementController]] — Produces `yaw_effort` and `speed_effort`
- [[PWMController]] — Alternative path that sends PWM via MAVLink
- [[ObjectDetector]] — Source of `dsc` topic