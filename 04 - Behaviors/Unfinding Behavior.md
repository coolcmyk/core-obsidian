---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# Unfinding Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/unfinding.py`

## Overview

Reverse-direction search behavior. Mirrors [[Finding Behavior]] but with the yaw direction reversed to cover the opposite sweep direction. Paired as Unfinding_Fallback + Unfinding_Execution.

## Inheritance

```
Unfinding_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
Unfinding_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### Unfinding_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | Target is detected — no need to search |
| RUNNING | Evaluating detection state |
| FAILURE | Target not detected — need to search (reverse) |

### Unfinding_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | Target detected during reverse sweep |
| RUNNING | Sweeping in reverse direction to find target |
| FAILURE | (not typically used) |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#detected\|detected]] | `Bool` | Whether target is detected |
| Subscribed | [[Topic Registry#dsc\|dsc]] | `Float64` | DSC value |
| Subscribed | [[Topic Registry#heading_deg\|heading_deg]] | `Float64` | Current heading |
| Published | [[Topic Registry#yaw_effort\|yaw_effort]] | `Float64` | Reversed yaw effort for sweep |
| Published | [[Topic Registry#speed_effort\|speed_effort]] | `Float64` | Forward speed during search |

## Key Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `sweep_yaw` | `float` | (config) | Negative of Finding's yaw effort |

## Notes

- Reverses yaw relative to [[Finding Behavior]] to sweep the opposite direction
- Used when the initial sweep direction fails to find the target

## Cross-References

- [[Finding Behavior]]
- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
- [[Movement Controller (BT)]]
