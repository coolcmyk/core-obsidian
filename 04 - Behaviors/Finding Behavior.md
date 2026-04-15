---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# Finding Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/finding.py`

## Overview

Searches for a target by performing a directional sweep. Rotates the ASV in a sweeping pattern until the target is detected by vision. Paired as Finding_Fallback + Finding_Execution.

## Inheritance

```
Finding_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
Finding_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### Finding_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | Target is detected — no need to search |
| RUNNING | Evaluating detection state |
| FAILURE | Target not detected — need to search |

### Finding_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | Target detected during sweep |
| RUNNING | Sweeping to find target |
| FAILURE | (not typically used) |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#detected\|detected]] | `Bool` | Whether target is detected |
| Subscribed | [[Topic Registry#dsc\|dsc]] | `Float64` | DSC value (may refine search) |
| Subscribed | [[Topic Registry#heading_deg\|heading_deg]] | `Float64` | Current heading for sweep logic |
| Published | [[Topic Registry#yaw_effort\|yaw_effort]] | `Float64` | Yaw effort for sweep rotation |
| Published | [[Topic Registry#speed_effort\|speed_effort]] | `Float64` | Forward speed during search |

## Key Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `sweep_yaw` | `float` | (config) | Yaw effort applied during sweep |
| `sweep_speed` | `float` | (config) | Forward speed during search |

## Notes

- Performs a directional sweep (e.g., oscillating yaw) to locate the target
- Complement of [[Unfinding Behavior]] which reverses the sweep direction

## Cross-References

- [[Unfinding Behavior]]
- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
- [[Movement Controller (BT)]]
