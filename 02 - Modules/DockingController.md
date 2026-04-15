---
tags:
  - class
  - DockingController
  - core/mission
  - docking
  - PID
type: class
---

# DockingController

> [!info] Package & Location
> **Package:** `core.core.mission`
> **File:** `core/core/mission/docking.py`

## Purpose

GPS-based PID docking controller with waypoint recording and playback. Navigates the vehicle to a target GPS coordinate using dual PID loops (yaw + speed) and supports lat/lon recording for autonomous return-to-dock maneuvers.

## Constructor

```python
__init__(self, target_lat=None, target_lon=None)
```

| Parameter     | Type  | Default | Description                        |
| ------------- | ----- | ------- | ---------------------------------- |
| `target_lat`  | float | `None`  | Target latitude for docking        |
| `target_lon`  | float | `None`  | Target longitude for docking       |

## PID Gains

| Parameter    | Value | Domain      |
| ------------ | ----- | ----------- |
| `Kp_yaw`    | 200   | Yaw control |
| `Ki_yaw`    | 0.5   | Yaw control |
| `Kd_yaw`    | 20    | Yaw control |
| `Kp_speed`  | 100   | Speed control|

## Constants

| Constant                     | Value  | Description                                       |
| ---------------------------- | ------ | ------------------------------------------------- |
| `MAX_EFFORT`                 | 300    | Maximum control effort output                     |
| `MIN_EFFORT`                 | -300   | Minimum control effort output                     |
| `max_integral`               | 6.0    | Anti-windup integral clamp                        |
| `docking_distance_threshold` | 1.0m   | Distance (m) to consider docked                   |
| `alignment_threshold`        | 0.3rad | Heading alignment tolerance (≈17°)                |

## Public Methods

### `calculate_control_efforts(current_lat, current_lon, heading, dt) -> (yaw_effort, speed_effort)`

Computes PID-based yaw and speed control efforts given current GPS position and heading. Returns clamped values within `[MIN_EFFORT, MAX_EFFORT]`.

### `set_target(lat, lon)`

Sets the docking target GPS coordinates.

### `start_docking()`

Initiates the docking sequence — resets integrators and begins approach.

### `start_lat_lon_recording()`

Begins recording GPS waypoints for playback.

### `record_lat_lon()`

Records the current GPS position as a waypoint.

### `execute_playback_latlon()`

Starts autonomous playback of recorded waypoints.

### `get_distance_to_target() -> float`

Returns the Haversine distance (meters) to the target coordinates.

### `reset_controller()`

Resets all PID states (integral, previous error) and clears recorded waypoints.

### `update_pid_gains()`

Dynamically updates PID gains (e.g., from ROS2 parameter callbacks).

## Integration with ROS2

This controller is composed into [[MovementController]], which wraps its output into `yaw_effort` and `speed_effort` ROS2 topics.

## Related Notes

- [[MovementController]] — Host ROS2 node that composes DockingController
- [[PIDController]] — Separate yaw PID node (used alongside docking)
- [[PixhawkController]] — Provides GPS heading data consumed by docking
- [[MotorController]] — Converts docking efforts to PWM