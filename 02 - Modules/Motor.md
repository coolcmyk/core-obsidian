---
tags:
  - class
  - Motor
  - core/utils
  - differential-drive
  - PWM
type: class
---

# Motor

> [!info] Package & Location
> **Package:** `core.core.utils`
> **File:** `core/core/utils/motor.py`

## Purpose

Differential-drive motor model that abstracts PWM signal computation. Translates high-level control efforts into raw PWM values for horizontal (strafe) and vertical (thrust) motors.

## Class Constants

| Constant       | Value | Description                            |
| -------------- | ----- | -------------------------------------- |
| `STANDBY`      | 1500  | Neutral PWM value (no movement)        |
| `KILL_BUTTON` | 1200  | PWM value interpreted as kill switch   |
| `KILL_ON`      | 1500  | Kill switch engaged PWM value          |
| `KILL_OFF`     | 1800  | Kill switch disengaged PWM value       |

## Constructor

```python
__init__(self, node, offset_horizontal=200, motor_adjust=0)
```

| Parameter          | Type  | Default | Description                                     |
| ------------------ | ----- | ------- | ----------------------------------------------- |
| `node`             | `Node`| —       | ROS2 node reference for logging                  |
| `offset_horizontal`| `int` | 200     | Base PWM offset for horizontal (strafe) motor    |
| `motor_adjust`     | `int` | 0       | Additional adjustment applied to motor outputs   |

## Public Methods

### `calculateSpeed(control_effort) -> int`

Converts a control effort value to an absolute PWM signal:

```
PWM = 1500 + control_effort
```

The result is clamped to valid PWM range.

| Parameter        | Type  | Description               |
| ---------------- | ----- | ------------------------- |
| `control_effort` | `int` | Signed effort value       |
| **Returns**      | `int` | Absolute PWM value        |

### `autonomous(control_effort_x=50, control_effort_y=300) -> dict`

Computes PWM values for both motors in autonomous mode. Returns a dictionary:

```python
{MOTOR_X: pwm_x, MOTOR_Y: pwm_y}
```

| Parameter          | Type  | Default | Description                          |
| ------------------ | ----- | ------- | ------------------------------------ |
| `control_effort_x` | `int` | 50      | Strafe/thrust effort (horizontal)    |
| `control_effort_y` | `int` | 300     | Forward/reverse effort (vertical)   |

## PWM Output Model

```
Strateg:  1500 + offset_horizontal + control_effort_x
Forward:   1500 + control_effort_y
```

Both values are clamped to `[1100, 1900]` (standard servo range).

## Related Notes

- [[MotorController]] — ROS2 node that calls `Motor.autonomous()`
- [[PWMController]] — Sends PWM values to Pixhawk via MAVLink
- [[MovementController]] — Produces control efforts consumed by Motor