---
type: moc
tags: [moc, messages]
---

# Messages MOC

Custom ROS2 message definitions for KKI-25. Two variants exist: [[core_msgs]] (ROV) and [[core_msgs_asv]] (ASV).

## All Messages

| Message | Fields | Description |
|---------|--------|-------------|
| [[AutoControl]] | `data: uint8` + 12 constants | Mission state machine phases |
| [[Camera]] | `brightness`, `contrast`, `gamma` | Camera adjustment parameters |
| [[Config]] | `back_adjust`, `bow_adjust`, `azimuth_adjust`, `data` | Hardware thruster trim values |
| [[Controller]] | ROV: `x,y,linear_y,angular_z,yaw` + `data`; ASV: `data` only | Control mode + motion commands |
| [[Detection]] | `orange_flare`, `red_green_gate`, `red_gate`, `green_gate`, `flare_count`, `red_flare`, `yellow_flare`, `blue_flare`, `bucket_count`, `red_bucket_count`, `blue_bucket_count` | Vision detection results |
| [[KillSwitch]] | `data: uint8` + 3 constants | Hardware kill switch state |
| [[Mission]] | `data: uint8` + 4 constants | Mission type enum |
| [[MuxState]] | *(empty)* | Multiplexer state placeholder |
| [[ObjectCount]] | `red: uint16`, `green: uint16` | Count of colored objects |
| [[Option]] | 12× uint8 + 4 constants | Operational mode selector |
| [[Pixhawk]] | `lon`, `lat`, `alt`, `msg_spd`, `msg_heading` | GPS/IMU telemetry |
| [[Pwm]] | `channels: uint16[12]` + IDLE constant | 12-channel PWM output |
| [[StateObject]] | `red_buoy`, `green_buoy`, `blue_box`, `green_box`, `dsc` | Detected object states |

## Key Difference: ROV vs ASV

The **only structural difference** is in [[Controller]]:
- **core_msgs** (`Controller.msg`): `float32 x, y, linear_y, angular_z, yaw` + `uint8 data` — full motion commands
- **core_msgs_asv** (`Controller.msg`): `uint8 data` only — control mode only

All other 12 messages are **identical** between the two packages.

## AutoControl Mission Phases

| Constant | Value | Phase |
|----------|-------|-------|
| `MANUAL` | 0 | Manual control |
| `MISSION_FIND_RIVER` | 1 | Search for river entry |
| `MISSION_RIVER` | 2 | Navigate river |
| `MISSION_FIND_SEA` | 3 | Search for sea |
| `MISSION_SEA` | 4 | Navigate sea |
| `MISSION_FIND_TURN` | 5 | Search for turn point |
| `MISSION_TURN` | 6 | Execute turn |
| `MISSION_GREEN` | 7 | Green box task |
| `MISSION_BLUE` | 8 | Blue box task |
| `MISSION_DOCKING` | 9 | Return to dock |
| `MISSION_DONE` | 10 | Mission complete |
| `TRIAL` | 11 | Trial mode |

## Related
- [[Packages MOC]]
- [[Topic Registry]]