---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# Docking Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/docking.py`

## Overview

GPS-based autonomous docking behavior. Navigates the ASV back to the saved dock coordinates using GPS heading and distance calculations. Succeeds when the ASV is within 1 meter of the dock target. Paired as Docking_Fallback + Docking_Execution.

## Inheritance

```
Docking_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
Docking_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### Docking_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | Distance to dock < 1m — already docked |
| RUNNING | Evaluating distance |
| FAILURE | Distance to dock ≥ 1m — need to navigate |

### Docking_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | Distance to dock < 1m |
| RUNNING | Navigating toward dock coordinates |
| FAILURE | Dock coordinates not set |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#dock_lat\|dock_lat]] | `Float64` | Target dock latitude |
| Subscribed | [[Topic Registry#dock_lon\|dock_lon]] | `Float64` | Target dock longitude |
| Subscribed | [[Topic Registry#pixhawk\|pixhawk]] | `Pixhawk` | Current GPS position |
| Subscribed | [[Topic Registry#heading_deg\|heading_deg]] | `Float64` | Current heading |
| Published | [[Topic Registry#yaw_effort\|yaw_effort]] | `Float64` | Yaw effort toward dock |
| Published | [[Topic Registry#speed_effort\|speed_effort]] | `Float64` | Forward speed toward dock |

## Key Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `dock_distance_threshold` | `float` | `1.0` | Distance in meters to declare docking SUCCESS |
| `approach_speed` | `float` | (config) | Speed while approaching dock |

## Notes

- Dock coordinates are saved by [[InitialDock Behavior]] at mission start
- Uses Haversine formula for distance calculation between GPS coordinates
- Heading is computed as bearing from current position to dock target
- Final mission behavior in the [[Mission Sequence]]

## Cross-References

- [[InitialDock Behavior]]
- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
- [[Mission Sequence]]
- [[Movement Controller (BT)]]
