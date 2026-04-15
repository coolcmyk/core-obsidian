---
tags:
  - class
  - MovementSimulator
  - core_control
  - ROS2-node
  - simulation
  - pygame
type: class
---

# MovementSimulator

> [!info] Package & Location
> **Package:** `core_control.core_control`
> **File:** `core_control/core_control/movement_simulator.py`

## Purpose

Pygame-based 2D simulator for testing autonomous navigation without hardware. Simulates vessel physics, GPS, heading, and RC channels, providing a complete mock of [[PixhawkController]] and [[MovementController]] manual inputs for development and debugging.

## ROS2 Node

- **Node name:** `"movement_simulator_node"`

## Inner Class: Vehicle

2D physics model representing the vessel:

| Attribute     | Type    | Description                          |
| ------------- | ------- | ------------------------------------ |
| `position`    | (x, y)  | 2D position in simulation space (m) |
| `heading`     | float   | Heading angle (radians)              |
| `speed`       | float   | Forward speed (m/s)                  |
| `yaw_rate`    | float   | Turning rate (rad/s)                 |

The vehicle model includes:
- Differential drive kinematics
- Linear drag model (speed and yaw damping)
- GPS coordinate projection from (x, y) to (lat, lon)
- Heading compass simulation with noise

## Published Topics

| Topic          | Message Type | Description                          |
| -------------- | ------------ | ------------------------------------ |
| `manual_yaw`   | `Float64`    | Simulated manual yaw input           |
| `manual_speed` | `Float64`    | Simulated manual speed input         |
| `pixhawk`      | `Pixhawk`    | Mock Pixhawk telemetry (GPS, heading)|
| `rc5`          | `Float64`    | Mock RC channel 5 value              |

## Subscribed Topics

| Topic          | Message Type | Description                          |
| -------------- | ------------ | ------------------------------------ |
| `yaw_effort`   | `Float64`    | Yaw control effort (autonomous)      |
| `speed_effort` | `Float64`    | Speed control effort (autonomous)     |

## Keyboard Controls

| Key | Action                                    |
| --- | ----------------------------------------- |
| W   | Increase forward speed (manual mode)      |
| A   | Turn left (manual mode)                   |
| S   | Decrease forward speed / reverse          |
| D   | Turn right (manual mode)                  |
| 1   | Set RC5 to mode 1 (e.g., autonomous)      |
| 2   | Set RC5 to mode 2                          |
| 3   | Set RC5 to mode 3 (e.g., manual override) |

## Simulation Architecture

```
┌─────────────────────────────────────────┐
│         Pygame Window (2D Top-Down)     │
│                                         │
│    Vehicle ─── movement ──► position     │
│       ▲                               │  │
│       │                               ▼  │
│    Physics ◄── yaw_effort, speed_effort │
│       │                                  │
│       └──► pixhawk (mock GPS + heading) │
│       └──► rc5 (mock RC channel)         │
│                                         │
│    Keyboard ──► manual_yaw, manual_speed│
└─────────────────────────────────────────┘
```

## Use Cases

- **Development**: Test autonomous control logic without a physical boat
- **Debugging**: Inspect PID behavior, docking approaches, and search patterns
- **Demo**: Show autonomous behavior to stakeholders
- **CI**: Potentially used in automated testing pipelines

## Related Notes

- [[PixhawkController]] — Hardware equivalent that this simulator replaces
- [[MovementController]] — Consumes mock `pixhawk` and RC values
- [[MotorController]] — Receives effort values, produces mocked PWM
- [[PIDController]] — Works identically with simulated or real inputs
- [[ESPController]] — Not simulated (battery/kill switch data)