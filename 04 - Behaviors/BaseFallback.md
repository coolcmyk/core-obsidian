---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# BaseFallback

**Package**: [[core_behavior_tree]]
**File**: `behaviors/base.py`

## Overview

Abstract base class for fallback behaviors. Fallback behaviors act as gatekeepers — they determine whether the paired [[BaseExecution|Execution]] behavior should run. If the fallback returns `FAILURE`, the execution proceeds.

## Inheritance

```
BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Class Definition

```python
class BaseFallback(BaseBehavior):
```

## Key Methods

| Method | Type | Description |
|--------|------|-------------|
| `fallback()` | `abstract` | Core fallback logic. Returns `py_trees.common.Status` |
| `update()` | method | Calls `fallback()` and returns its result |

## Status Conditions

| Status | Condition |
|--------|-----------|
| SUCCESS | Precondition met, execution is NOT needed — skip execution |
| RUNNING | Evaluating precondition, not yet decided |
| FAILURE | Precondition NOT met, execution IS needed — proceed to execution |

## Notes

- Fallback returning `FAILURE` means "we need to execute" — this triggers the paired Execution behavior
- Fallback returning `SUCCESS` means "precondition already satisfied" — skip execution
- Each mission phase has a paired Fallback + Execution behavior

## Cross-References

- [[BaseBehavior]]
- [[BaseExecution]]
- [[Behavior Tree]]
