---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# Initial Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/initial.py`

## Overview

First behavior in the boot sequence. Waits for the Pixhawk to enter `AUTO` mode, then rotates the ASV toward a target heading. Paired as Initial_Fallback + Initial_Execution under a `py_trees.composites.Selector`.

## Inheritance

```
Initial_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
Initial_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### Initial_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | Pixhawk mode is `AUTO` — initial alignment already done |
| RUNNING | Waiting for `AUTO` mode |
| FAILURE | (not used) |

### Initial_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | Current heading is within tolerance of target heading |
| RUNNING | Actively turning toward target heading |
| FAILURE | Pixhawk mode is not `AUTO` |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#pxmode\|pxmode]] | `String` | Pixhawk flight mode |
| Subscribed | [[Topic Registry#heading_deg\|heading_deg]] | `Float64` | Current heading in degrees |
| Subscribed | [[Topic Registry#initial_heading\|initial_heading]] | `Float64` | Target heading to align to |
| Published | [[Topic Registry#yaw_effort\|yaw_effort]] | `Float64` | Yaw effort to turn toward heading |

## Key Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `heading_tolerance` | `float` | (config) | Degrees of acceptable heading error |

## Cross-References

- [[BaseExecution]]
- [[BaseFallback]]
- [[InitialDock Behavior]]
- [[Pixhawk Interface]]
- [[Behavior Tree]]
- [[Movement Controller (BT)]]
