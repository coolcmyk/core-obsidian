---
tags:
  - message
  - ros2-msg
type: message
---

# Pixhawk

> Navigation telemetry relayed from the Pixhawk flight controller (GPS position, speed, heading).

## Package

- [[core_msgs]]
- [[core_msgs_asv]]

> **ROV vs ASV:** Identical in both packages.

## Constants

None.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| lon | float64 | Longitude (degrees) |
| lat | float64 | Latitude (degrees) |
| alt | float64 | Altitude (m) |
| msg_spd | float64 | Speed (m/s) |
| msg_heading | int16 | Heading (degrees) |

## Usage

- Published by [[PixhawkController]]
- Subscribed by [[MovementController]], [[GCS]], and behavior nodes
- See [[Topic Registry]] for the exact topic names