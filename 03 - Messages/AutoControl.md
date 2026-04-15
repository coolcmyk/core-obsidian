---
tags:
  - message
  - ros2-msg
type: message
---

# AutoControl

> Enum-style message that selects which autonomous control mode the vehicle is running.

## Package

- [[core_msgs]]
- [[core_msgs_asv]]

> **ROV vs ASV:** Identical in both packages.

## Constants

| Name | Value |
|------|-------|
| MANUAL | 0 |
| MISSION_FIND_RIVER | 1 |
| MISSION_RIVER | 2 |
| MISSION_FIND_SEA | 3 |
| MISSION_SEA | 4 |
| MISSION_FIND_TURN | 5 |
| MISSION_TURN | 6 |
| MISSION_GREEN | 7 |
| MISSION_BLUE | 8 |
| MISSION_DOCKING | 9 |
| MISSION_DONE | 10 |
| TRIAL | 11 |

## Fields

| Field | Type | Description |
|-------|------|-------------|
| data | uint8 | Current auto-control mode (use constants) |

## Usage

- See [[Topic Registry]] for topics that carry this message
- See [[AutoController]] for the node that publishes it