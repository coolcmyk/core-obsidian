---
tags:
  - message
  - ros2-msg
type: message
---

# Option

> Per-mission tuning flags that indicate which controller option each mission should use.

## Package

- [[core_msgs]]
- [[core_msgs_asv]]

> **ROV vs ASV:** Identical in both packages.

## Constants

| Name | Value |
|------|-------|
| SKIP | 255 |
| COLOR | 1 |
| OBJECT | 2 |
| NONE | 0 |

## Fields

| Field | Type | Description |
|-------|------|-------------|
| manual | uint8 | Option for manual mode |
| mission_find_river | uint8 | Option for find-river mission |
| mission_river | uint8 | Option for river mission |
| mission_find_sea | uint8 | Option for find-sea mission |
| mission_sea | uint8 | Option for sea mission |
| mission_find_turn | uint8 | Option for find-turn mission |
| mission_turn | uint8 | Option for turn mission |
| mission_green | uint8 | Option for green mission |
| mission_blue | uint8 | Option for blue mission |
| mission_docking | uint8 | Option for docking mission |
| trial | uint8 | Option for trial mode |
| data | uint8 | General option value |

## Usage

- See [[Topic Registry]] for topics that carry this message