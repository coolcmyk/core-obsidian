---
tags:
  - class
  - PIDController
  - core_control
  - ROS2-node
  - PID
  - yaw
type: class
---

# PIDController

> [!info] Package & Location
> **Package:** `core_control.core_control`
> **File:** `core_control/core_control/pid_controller.py`

## Purpose

Yaw PID controller using the `simple_pid` library. Provides both standard and adaptive PID updates for heading stabilization, with output clamping to `[−300, 300]` to match PWM motor limits.

## ROS2 Node

- **Node name:** `"pid_controller"`

## Constructor

```python
__init__(self, kp, ki, kd, setpoint=0.0)
```

| Parameter   | Type  | Default | Description                        |
| ----------- | ----- | ------- | ---------------------------------- |
| `kp`        | float | —       | Proportional gain                  |
| `ki`        | float | —       | Integral gain                       |
| `kd`        | float | —       | Derivative gain                     |
| `setpoint`  | float | `0.0`   | Target heading/setpoint             |

## Output Clamping

All PID output is clamped to `[-300, 300]` to prevent exceeding motor PWM limits:

```python
output = max(-300, min(300, pid_output))
```

## Public Methods

### `update(measurement) -> float`

Standard PID update with the current measurement (e.g., current yaw angle).

| Parameter     | Type   | Description                    |
| ------------- | ------ | ------------------------------- |
| `measurement` | float  | Current process variable value |
| **Returns**   | float  | Clamped control effort `[-300, 300]`|

### `adaptive_update(measurement) -> float`

Adaptive PID update that adjusts gains dynamically based on error magnitude. Useful for large heading corrections where steady-state tuning is too slow.

| Parameter     | Type   | Description                    |
| ------------- | ------ | ------------------------------- |
| `measurement` | float  | Current process variable value |
| **Returns**   | float  | Clamped control effort `[-300, 300]`|

### `set_setpoint(setpoint)`

Updates the target setpoint for the PID loop.

### `set_gains(kp, ki, kd)`

Dynamically updates all three PID gains.

### `get_gains() -> tuple`

Returns the current gains as `(kp, ki, kd)`.

## Integration Notes

- Used inside [[MovementController]] for yaw stabilization
- Gains can be updated at runtime via `kp`, `ki`, `kd` ROS2 topics
- The `simple_pid` library handles windup protection internally

## Related Notes

- [[MovementController]] — Composes and drives this PID controller
- [[DockingController]] — Has its own separate PID for docking
- [[MotorController]] — Consumes the effort output
- [[FindMode]] — Sets heading setpoints consumed by PID