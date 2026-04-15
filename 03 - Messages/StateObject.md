---
tags:
  - message
  - ros2-msg
type: message
---

# StateObject

> Represents the current state of competition objects (buoys, boxes) as perceived by the state machine.

## Package

- [[core_msgs]]
- [[core_msgs_asv]]

> **ROV vs ASV:** Identical in both packages.

## Constants

None.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| red_buoy | uint8 | Red buoy state |
| green_buoy | uint8 | Green buoy state |
| blue_box | uint8 | Blue box state |
| green_box | uint8 | Green box state |
| dsc | float64 | Distance / descriptor value |

## Usage

- See [[Topic Registry]] for topics that carry this message