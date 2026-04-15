---
tags:
  - message
  - ros2-msg
type: message
---

# Camera

> Carries camera image-processing parameters that can be adjusted at runtime.

## Package

- [[core_msgs]]
- [[core_msgs_asv]]

> **ROV vs ASV:** Identical in both packages.

## Constants

None.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| brightness | int16 | Brightness adjustment value |
| contrast | int16 | Contrast adjustment value |
| gamma | float64 | Gamma correction factor |

## Usage

- See [[Topic Registry]] for topics that carry this message