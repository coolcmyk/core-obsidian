---
tags:
  - class
  - FindMode
  - core/mission
  - search
  - arena
  - heading
type: class
---

# FindMode

> [!info] Package & Location
> **Package:** `core.core.mission`
> **File:** `core/core/mission/find_mode.py`

## Purpose

Determines the search direction and heading strategy based on the current arena and the vessel's heading. Used during "Finding" missions to select the optimal sweep direction to locate a target buoy or docking station.

## Constructor

```python
__init__(self, node, arena)
```

| Parameter | Type   | Description                                    |
| --------- | ------ | ---------------------------------------------- |
| `node`    | `Node` | ROS2 node reference for logging and parameters  |
| `arena`   | `str`  | Current arena identifier (e.g., "A", "B", etc.)|

## Constants

| Constant   | Value | Description                        |
| ---------- | ----- | ---------------------------------- |
| `GO_LEFT`  | -200  | Effort value for left turn search  |
| `GO_RIGHT` | 200   | Effort value for right turn search |

## Public Methods

### `set_initial_heading()`

Records the current heading as the starting reference for the search pattern. Must be called at the start of a Finding mission to establish the baseline.

### `set_range()`

Sets the heading range bounds based on the arena configuration and initial heading. Used to limit the search sweep to a reasonable arc rather than a full 360° rotation.

### `get_heading() -> float`

Returns the current target heading for the search pattern. This value is fed into the PID controller to steer the vessel.

### `get_state() -> str`

Returns the current search state (e.g., "left_sweep", "right_sweep", "found"). Determines which direction to search next.

## Arena Direction Arrays

The `Direction` class (or module) contains arrays indexed by arena that specify the initial search direction:

```python
# Pseudocode for direction selection
if arena in Direction.left_arenas:
    search_effort = GO_LEFT   # -200
else:
    search_effort = GO_RIGHT  # 200
```

This ensures that the vessel always turns toward the side of the course where the target is expected to be, based on the known arena layout.

## Search Strategy

```
┌──────────────────────────────────────┐
│ Finding Mission Start               │
│   ├── set_initial_heading()          │
│   ├── set_range()                    │
│   └── Loop:                          │
│       ├── get_heading() ──► PID      │
│       ├── get_state() ──► BT check   │
│       └── If target detected: exit   │
└──────────────────────────────────────┘
```

## Related Notes

- [[BehaviorTreeNode]] — Ticks the Finding mission that uses FindMode
- [[MissionTreeBuilder]] — Creates Finding sequence with FindMode
- [[PIDController]] — Consumes the heading from `get_heading()`
- [[ParameterBlackboard]] — Publishes `arena` that initializes FindMode