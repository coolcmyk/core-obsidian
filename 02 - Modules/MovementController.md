---
tags:
  - class
  - MovementController
  - core_control
  - ROS2-node
  - docking
  - waypoint
type: class
---

# MovementController

> [!info] Package & Location
> **Package:** `core_control.core_control`
> **File:** `core_control/core_control/movement_controller.py`

## Purpose

High-level movement orchestrator for the vessel. Handles keyboard/RC input, autonomous docking, and waypoint recording/playback. Composes [[DockingController]], [[PIDController]], and keyboard input into a unified control loop running at 50 Hz.

## ROS2 Node

- **Node name:** `"movement_controller"`
- **Loop rate:** 50 Hz

## Enums

### `Waypoint`

| Value        | Description                              |
| ------------ | ---------------------------------------- |
| `IDLE`       | No waypoint activity                     |
| `START`      | Waypoint recording initiated            |
| `DOCKING`    | Actively docking to target              |

### `Gcs`

| Value                | Description                              |
| -------------------- | ---------------------------------------- |
| `IDLE`               | No GCS command                           |
| `TAKE_PHOTO_CAMERA_1`| Capture from front camera                |
| `TAKE_PHOTO_CAMERA_2`| Capture from rear/down camera            |

### `RecordingState`

| Value               | Description                                  |
| --------------------| -------------------------------------------- |
| `IDLE`              | No recording in progress                     |
| `RECORDING`         | Actively recording waypoints                 |
| `RETURNING_TO_START`| Playing back recorded waypoints (reverse)    |
| `PLAYING_BACK`      | Playing back recorded waypoints (forward)  |

## Constructor & Composition

Composes:
- [[DockingController]] — GPS-based docking
- [[PIDController]] — Yaw stabilization
- `KeyboardInput` — Keyboard/RC manual control

## Published Topics

| Topic           | Message Type  | Description                          |
| --------------- | ------------- | ------------------------------------ |
| `yaw_effort`    | `Float64`     | Calculated yaw effort output         |
| `speed_effort`  | `Float64`     | Calculated speed effort output      |
| `error`         | `Float64`     | Error signal for debugging           |

## Subscribed Topics

| Topic           | Message Type  | Description                              |
| --------------- | ------------- | ---------------------------------------- |
| `pixhawk`       | `Pixhawk`     | GPS + heading from Pixhawk               |
| `pwm`           | `Pwm`         | Current PWM state                        |
| `rc5`           | `Float64`     | RC channel 5 input                       |
| `rc6`           | `Float64`     | RC channel 6 input                       |
| `manual_yaw`    | `Float64`     | Manual yaw from keyboard/simulator       |
| `manual_speed`  | `Float64`     | Manual speed from keyboard/simulator     |
| `kp`            | `Float64`     | Dynamic proportional gain               |
| `ki`            | `Float64`     | Dynamic integral gain                    |
| `kd`            | `Float64`     | Dynamic derivative gain                 |

## Control Flow

```
┌─────────────────────────────────────┐
│       50 Hz Control Loop             │
│                                     │
│  Manual Input ──┐                   │
│                  ├──► Mode Select ──►│──► yaw_effort
│  Docking PID ───┘                   │──► speed_effort
│                                     │
│  Waypoint Recording/Playback ──────►│──► error
└─────────────────────────────────────┘
```

## Related Notes

- [[DockingController]] — GPS docking logic composed in this node
- [[PIDController]] — Yaw PID composed in this node
- [[MotorController]] — Consumes `yaw_effort` and `speed_effort`
- [[PixhawkController]] — Provides `pixhawk` and RC channel data
- [[MovementSimulator]] — Test replacement for this node