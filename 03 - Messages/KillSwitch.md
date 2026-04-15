---
tags:
  - message
  - ros2-msg
type: message
---

# KillSwitch

> Carries the hardware kill-switch state (on / off).

## Package

- [[core_msgs]]
- [[core_msgs_asv]]

> **ROV vs ASV:** Identical in both packages.

## Constants

| Name | Value |
|------|-------|
| HARDWARE_ON | 1 |
| HARDWARE_OFF | 0 |
| DEFAULT | 0 |

## Fields

| Field | Type | Description |
|-------|------|-------------|
| data | uint8 | Hardware kill-switch state (use constants) |

## Usage

- See [[Topic Registry]] for topics that carry this message
- See [[PWMController]] for the node that reads this