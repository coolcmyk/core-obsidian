---
tags:
  - message
  - ros2-msg
type: message
---

# Mission

> Enum-style message that selects the current mission phase.

## Package

- [[core_msgs]]
- [[core_msgs_asv]]

> **ROV vs ASV:** Identical in both packages.

## Constants

| Name | Value |
|------|-------|
| AVOID_ORANGE_FLARE | 0 |
| NAVIGATION | 1 |
| BUMP | 2 |
| BUCKET | 3 |

## Fields

| Field | Type | Description |
|-------|------|-------------|
| data | uint8 | Current mission mode (use constants) |

## Usage

- See [[Topic Registry]] for topics that carry this message
- See [[AutoController]] for the node that publishes it