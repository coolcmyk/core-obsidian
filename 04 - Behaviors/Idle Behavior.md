---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# Idle Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/idle.py`

## Overview

Waits for the mission index to reach 100 (a sentinel value indicating mission complete or system reset). Used as the final behavior or default state. Paired as Idle_Fallback + Idle_Execution.

## Inheritance

```
Idle_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
Idle_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### Idle_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | Mission == 100 — idle condition met |
| RUNNING | Evaluating |
| FAILURE | Mission ≠ 100 — need to wait |

### Idle_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | Mission value is 100 |
| RUNNING | Waiting for mission to reach 100 |
| FAILURE | (not used) |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#mission\|mission]] | `UInt8` | Current mission index |

## Key Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `target_mission` | `int` | `100` | Mission value to wait for |

## Notes

- Mission value 100 is a sentinel — it signals the end of the mission sequence
- While idle, the ASV issues no movement commands (stopped state)
- Can serve as a safe state while waiting for external commands

## Cross-References

- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
- [[Mission Sequence]]
