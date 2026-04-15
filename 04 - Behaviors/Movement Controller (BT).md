---
tags:
  - behavior
  - behavior-tree
  - utility
type: behavior
---

# Movement Controller (BT)

**Package**: [[core_behavior_tree]]
**File**: `behaviors/utils/movement.py`

## Overview

Utility class providing movement command functions for behavior implementations. Abstracts the effort-based movement system into simple function calls that publish to the motor effort topics.

## Class Definition

```python
class MovementController:
```

## Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `stop()` | — | Publishes zero effort on both yaw and speed |
| `go_straight(speed)` | `speed: float` | Publishes forward speed effort, zero yaw |
| `turn_left(effort)` | `effort: float` | Publishes yaw effort for left turn |
| `turn_right(effort)` | `effort: float` | Publishes yaw effort for right turn |
| `move(speed, yaw)` | `speed: float, yaw: float` | Publishes both speed and yaw effort simultaneously |

## Topics Published

| Topic | Type | Description |
|-------|------|-------------|
| [[Topic Registry#yaw_effort\|yaw_effort]] | `Float64` | Yaw motor effort (-1.0 to 1.0) |
| [[Topic Registry#speed_effort\|speed_effort]] | `Float64` | Speed motor effort (-1.0 to 1.0) |

## Usage Pattern

```python
class MyExecution(BaseExecution):
    def execute(self):
        movement = MovementController(self._ros_node)
        movement.go_straight(speed=0.5)
        return py_trees.common.Status.RUNNING
```

## Notes

- Efforts range from -1.0 to 1.0 (normalized)
- Actual PWM values are computed downstream by [[PWM Motor Model]]
- Each behavior creates its own `MovementController` instance in `setup()`

## Cross-References

- [[PWM Motor Model]]
- [[BaseExecution]]
- [[Behavior Tree]]
- [[Topic Registry]]
