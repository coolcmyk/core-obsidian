---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# Reverse Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/reverse.py`

## Overview

Flips the arena variable between `A` and `B`. This changes which side of the course the ASV operates on. Always returns `SUCCESS`. Paired as Reverse_Fallback + Reverse_Execution.

## Inheritance

```
Reverse_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
Reverse_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### Reverse_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | Arena already reversed — no action needed |
| RUNNING | Evaluating |
| FAILURE | Arena not yet reversed — proceed to execution |

### Reverse_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | Always — arena toggled successfully |
| RUNNING | Never — always completes in one tick |
| FAILURE | Never |

## Arena Toggle

| Current | Toggled |
|---------|---------|
| `A` | `B` |
| `B` | `A` |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#arena\|arena]] | `String` | Current arena side ("A" or "B") |
| Published | [[Topic Registry#arena\|arena]] | `String` | Toggled arena side |

## Notes

- Used at the start of a mission to select the correct arena configuration
- Affects which side of the course behaviors search/target
- Always returns `SUCCESS` to immediately advance the mission

## Cross-References

- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
- [[Mission Sequence]]
