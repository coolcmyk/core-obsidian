---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# BaseExecution

**Package**: [[core_behavior_tree]]
**File**: `behaviors/base.py`

## Overview

Abstract base class for execution behaviors. Execution behaviors encapsulate the primary logic for completing a task. They run when the corresponding [[BaseFallback|Fallback]] returns `FAILURE`.

## Inheritance

```
BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
```

## Class Definition

```python
class BaseExecution(BaseBehavior):
```

## Key Methods

| Method | Type | Description |
|--------|------|-------------|
| `execute()` | `abstract` | Core execution logic. Returns `py_trees.common.Status` |
| `update()` | method | Calls `execute()` and returns its result |

## Status Conditions

| Status | Condition |
|--------|-----------|
| SUCCESS | Task goal achieved |
| RUNNING | Task in progress, goal not yet met |
| FAILURE | Task cannot proceed (e.g., target lost, timeout) |

## Notes

- Each mission phase has a paired Execution + Fallback behavior
- Execution behaviors run the "happy path" logic
- Subscribed topics and published topics vary per concrete implementation

## Cross-References

- [[BaseBehavior]]
- [[BaseFallback]]
- [[Behavior Tree]]
