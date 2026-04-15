---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# Buoy Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/buoy.py`

## Overview

Approaches a detected buoy pair using the DSC (directional steering command) value. Tracks the target until it is lost for N consecutive frames, at which point the behavior succeeds. Paired as Buoy_Fallback + Buoy_Execution.

## Inheritance

```
Buoy_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
Buoy_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### Buoy_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | Never — always returns `FAILURE` so execution always runs |
| RUNNING | Never |
| FAILURE | Always — forces Buoy_Execution to run every tick |

### Buoy_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | Target lost (not detected) for `lost_threshold` consecutive frames |
| RUNNING | Target detected, actively steering toward buoy pair |
| FAILURE | (not used) |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#detected\|detected]] | `Bool` | Whether a buoy target is detected |
| Subscribed | [[Topic Registry#dsc\|dsc]] | `Float64` | Directional steering command from vision |
| Published | [[Topic Registry#yaw_effort\|yaw_effort]] | `Float64` | Yaw effort based on DSC |
| Published | [[Topic Registry#speed_effort\|speed_effort]] | `Float64` | Forward speed effort |

## Key Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `lost_threshold` | `int` | (config) | Number of frames target must be lost before SUCCESS |
| `lost_count` | `int` | `0` | Running count of consecutive frames without detection |
| `speed` | `float` | (config) | Forward speed effort while approaching |

## Notes

- Uses DSC value directly to compute yaw effort — proportional steering toward the buoy pair
- Buoy_Fallback always returns FAILURE to ensure continuous tracking

## Cross-References

- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
- [[Movement Controller (BT)]]
- [[Mission Sequence]]
