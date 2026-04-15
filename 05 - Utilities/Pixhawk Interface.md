---
tags:
  - pixhawk
  - hardware
  - mavlink
type: utility
---

# Pixhawk Interface

**Package**: [[core_behavior_tree]]
**File**: `pixhawk_controller/`

## Overview

The Pixhawk flight controller communicates with the Jetson via MAVLink over a serial UART connection. It provides GPS, heading, and RC channel data, and accepts RC override commands for autonomous control.

## Serial Connection

| Parameter | Value |
|-----------|-------|
| Device | `/dev/ttyUSB*` |
| Baud rate | `57600` |
| Protocol | MAVLink |

## Mode Mapping (RC Channel 8)

The Pixhawk mode is controlled by RC channel 8 value:

| RC8 Value | Mode | Description |
|-----------|------|-------------|
| ≤ 1300 | `HOLD` | ASV holds position (safety stop) |
| 1301 – 1700 | `MANUAL` | Manual RC control |
| > 1700 | `AUTO` | Autonomous behavior tree control |

## RC Channels Override

Autonomous motor commands are sent via `RC_CHANNELS_OVERRIDE` MAVLink message:

| RC Channel | Purpose | Maps To |
|------------|---------|---------|
| RC5 | Forward/aft | [[Topic Registry#rc5]] |
| RC6 | Yaw/lateral | [[Topic Registry#rc6]] |

The `PixhawkController` converts effort values from [[Topic Registry#yaw_effort]] and [[Topic Registry#speed_effort]] into RC channel values and sends them as MAVLink overrides.

## Published Topics

| Topic | Type | Description |
|-------|------|-------------|
| [[Topic Registry#pixhawk]] | `Pixhawk` | GPS lat/lon, heading, speed |
| [[Topic Registry#pxmode]] | `String` | Current Pixhawk mode (`HOLD`, `MANUAL`, `AUTO`) |
| [[Topic Registry#heading_deg]] | `Float64` | Compass heading in degrees |
| [[Topic Registry#rc5]] | `Float64` | RC channel 5 value |
| [[Topic Registry#rc6]] | `Float64` | RC channel 6 value |

## Subscribed Topics

| Topic | Type | Description |
|-------|------|-------------|
| [[Topic Registry#yaw_effort]] | `Float64` | Yaw effort for autonomous control |
| [[Topic Registry#speed_effort]] | `Float64` | Speed effort for autonomous control |

## Data Flow

```
Pixhawk (MAVLink UART)
    │
    ▼
PixhawkController (ROS2 Node)
    │
    ├── Publishes: pixhawk, pxmode, heading_deg, rc5, rc6
    │
    └── Subscribes: yaw_effort, speed_effort
            │
            ▼
        RC_CHANNELS_OVERRIDE (MAVLink)
            │
            ▼
        Pixhawk (Motor Output)
```

## Notes

- The system auto-detects the Pixhawk on `/dev/ttyUSB*` ports
- [[Initial Behavior]] and [[InitialDock Behavior]] both wait for `pxmode == AUTO`
- In `HOLD` mode, the behavior tree should not issue motor commands
- RC override values are scaled to the 1000–2000 PWM range expected by MAVLink

## Cross-References

- [[Initial Behavior]]
- [[InitialDock Behavior]]
- [[PWM Motor Model]]
- [[Topic Registry]]
- [[Behavior Tree]]
