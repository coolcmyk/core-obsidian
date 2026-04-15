---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# Box Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/box.py`

## Overview

Cycles the mission type through the sequence: `BUOY` → `GREEN_BOX` → `BLUE_BOX` → `DOCKING`. Always returns `SUCCESS` to advance the mission state machine. Paired as Box_Fallback + Box_Execution.

## Inheritance

```
Box_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
Box_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### Box_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | Mission type has already advanced past box phase |
| RUNNING | Evaluating |
| FAILURE | Mission type needs to cycle — proceed to execution |

### Box_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | Always — mission type cycled successfully |
| RUNNING | Never — always completes in one tick |
| FAILURE | Never |

## Mission Type Cycle

```
BUOY → GREEN_BOX → BLUE_BOX → DOCKING
```

| Current Type | Next Type |
|--------------|-----------|
| `BUOY` | `GREEN_BOX` |
| `GREEN_BOX` | `BLUE_BOX` |
| `BLUE_BOX` | `DOCKING` |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#mission_type\|mission_type]] | `String` | Current mission type |
| Published | [[Topic Registry#mission_type\|mission_type]] | `String` | Updated mission type |

## Key Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `cycle_sequence` | `list[str]` | `["BUOY", "GREEN_BOX", "BLUE_BOX", "DOCKING"]` |

## Notes

- Always returns `SUCCESS` — this behavior advances the internal state, not a physical task
- The `mission_type` drives which box [[Photo Behavior]] targets

## Cross-References

- [[Photo Behavior]]
- [[Buoy Behavior]]
- [[Docking Behavior]]
- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
- [[Mission Sequence]]
