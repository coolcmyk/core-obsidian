---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# Pass Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/pass.py`

## Overview

Navigates the ASV through a gate or passage (e.g., between buoy pairs). Uses a time threshold to determine successful passage — if the target remains detected for `time_threshold` seconds, the ASV has successfully passed through. Paired as Pass_Fallback + Pass_Execution.

## Inheritance

```
Pass_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
Pass_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### Pass_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | Target not detected — passage already complete |
| RUNNING | Evaluating |
| FAILURE | Target detected — need to navigate through |

### Pass_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | `time_threshold` seconds elapsed since entry (target detected) |
| RUNNING | Navigating through gate/passage |
| FAILURE | Target lost before threshold elapsed |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#detected\|detected]] | `Bool` | Whether target is in view |
| Subscribed | [[Topic Registry#dsc\|dsc]] | `Float64` | Steering command for gate centering |
| Published | [[Topic Registry#yaw_effort\|yaw_effort]] | `Float64` | Yaw effort to center on gate |
| Published | [[Topic Registry#speed_effort\|speed_effort]] | `Float64` | Forward speed through gate |

## Key Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `time_threshold` | `float` | `4.0` | Seconds of sustained detection before declaring SUCCESS |
| `start_time` | `float` | `None` | Timestamp when target first detected |
| `pass_speed` | `float` | (config) | Forward speed during passage |

## Notes

- `time_threshold=4.0s` is the default — assumes the ASV passes through in ~4 seconds at cruise speed
- Start time resets each time the target is reacquired

## Cross-References

- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
- [[Movement Controller (BT)]]
