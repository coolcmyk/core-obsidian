---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# InitialDock Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/initial_dock.py`

## Overview

Dock-specific initialization behavior. Waits for Pixhawk mode to be `AUTO`, then saves the current GPS coordinates as the dock location for later use by [[Docking Behavior]]. Paired as InitialDock_Fallback + InitialDock_Execution.

## Inheritance

```
InitialDock_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
InitialDock_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### InitialDock_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | Pixhawk mode is `AUTO` — dock coords already saved |
| RUNNING | Waiting for `AUTO` mode |
| FAILURE | (not used) |

### InitialDock_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | Dock coordinates saved successfully |
| RUNNING | Reading GPS and saving dock coordinates |
| FAILURE | Pixhawk mode is not `AUTO` |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#pxmode\|pxmode]] | `String` | Pixhawk flight mode |
| Subscribed | [[Topic Registry#pixhawk\|pixhawk]] | `Pixhawk` | GPS lat/lon from Pixhawk |
| Published | [[Topic Registry#dock_lat\|dock_lat]] | `Float64` | Saved dock latitude |
| Published | [[Topic Registry#dock_lon\|dock_lon]] | `Float64` | Saved dock longitude |

## Key Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `dock_saved` | `bool` | Whether dock coordinates have been saved |

## Notes

- Saves the ASV's current GPS position as the dock target
- These coordinates are consumed later by [[Docking Behavior]]

## Cross-References

- [[Initial Behavior]]
- [[Docking Behavior]]
- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
