---
tags:
  - message
  - ros2-msg
type: message
---

# Config

> Runtime configuration offsets for thruster/thrust-vector alignment.

## Package

- [[core_msgs]]
- [[core_msgs_asv]]

> **ROV vs ASV:** Identical in both packages.

## Constants

None.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| back_adjust | int16 | Rear thruster adjustment |
| bow_adjust | int16 | Bow thruster adjustment |
| azimuth_adjust | int16 | Azimuth adjustment |
| data | int16 | General config value |

## Usage

- See [[Topic Registry]] for topics that carry this message