---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# BaseBehavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/base.py`

## Overview

Abstract base class for all behaviors in the KKI-25 behavior tree. Inherits from `py_trees.behaviour.Behaviour` and adds ROS2 node injection support.

## Inheritance

```
BaseBehavior → py_trees.behaviour.Behaviour
```

## Class Definition

```python
class BaseBehavior(py_trees.behaviour.Behaviour):
```

## Key Methods

| Method | Type | Description |
|--------|------|-------------|
| `set_ros_node(cls, node)` | `classmethod` | Injects the ROS2 node into the class for publisher/subscriber creation |
| `setup()` | method | Initializes behavior state |
| `update()` | method | Returns `Status` — must be overridden by subclasses |

## Key Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `_ros_node` | `Node` | Class-level ROS2 node reference, set via `set_ros_node()` |

## Notes

- All concrete behaviors inherit from [[BaseBehavior]] either directly or through [[BaseExecution]] / [[BaseFallback]]
- The `set_ros_node()` classmethod must be called before tree setup to enable ROS2 communication
- Publishers and subscribers are typically created in the `setup()` method using `_ros_node`

## Cross-References

- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
