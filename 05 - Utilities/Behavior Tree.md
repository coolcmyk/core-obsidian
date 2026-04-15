---
tags:
  - behavior-tree
  - architecture
type: utility
---

# Behavior Tree

**Package**: [[core_behavior_tree]]

## Overview

The KKI-25 ASV uses a behavior tree (via `py_trees`) to manage mission execution. The tree is ticked at a fixed rate and evaluates behaviors from root to leaves, returning `SUCCESS`, `RUNNING`, or `FAILURE` at each node.

## Architecture

```
Root (Sequence)
├── Tasks (Selector)
│   ├── Initial_Fallback
│   ├── Initial_Execution
│   ├── InitialDock_Fallback
│   ├── InitialDock_Execution
│   └── ...
├── Mission Sequence (Selector)
│   ├── Mission 0: Reverse
│   ├── Mission 1: Buoy
│   ├── Mission 2: Finding
│   ├── Mission 3: Photo
│   ├── Mission 4: Unfinding
│   ├── Mission 5: Box
│   └── ...
└── Idle
```

## Execution / Fallback Pairs

Each mission behavior is implemented as a **Fallback + Execution pair** under a `py_trees.composites.Selector`:

```
Selector (Mission N)
├── Fallback    → "Is the precondition met? If SUCCESS, skip execution."
└── Execution   → "Perform the task. Return SUCCESS when done."
```

- **Fallback returns SUCCESS** → precondition satisfied, skip execution
- **Fallback returns FAILURE** → precondition not met, run execution
- This pattern ensures idempotency and clean state transitions

## MISSIONS_CONFIG

The mission sequence is defined in a configuration dictionary `MISSIONS_CONFIG` that maps mission indices to behavior constructors:

```python
MISSIONS_CONFIG = {
    0: (Reverse_Fallback, Reverse_Execution),
    1: (Buoy_Fallback, Buoy_Execution),
    2: (Finding_Fallback, Finding_Execution),
    3: (Photo_Fallback, Photo_Execution),
    4: (Unfinding_Fallback, Unfinding_Execution),
    5: (Box_Fallback, Box_Execution),
    # ...
}
```

- Mission index is tracked on the [[Topic Registry#mission]] topic
- Behaviors advance the mission index on `SUCCESS`
- [[Box Behavior]] additionally cycles `mission_type` for multi-target phases

## Base Classes

| Class | File | Description |
|-------|------|-------------|
| [[BaseBehavior]] | `behaviors/base.py` | Root base, wraps `py_trees.behaviour.Behaviour` |
| [[BaseExecution]] | `behaviors/base.py` | Execution base, requires `execute()` |
| [[BaseFallback]] | `behaviors/base.py` | Fallback base, requires `fallback()` |

## Tree Lifecycle

1. **Setup** — `BaseBehavior.set_ros_node(node)` injects ROS2 node
2. **Tick** — Tree ticks at fixed rate (e.g., 10 Hz)
3. **Evaluate** — Each Selector evaluates Fallback → Execution
4. **Transition** — On SUCCESS, mission index increments
5. **Repeat** — Until all missions complete or idle

## Cross-References

- [[Mission Sequence]]
- [[Topic Registry]]
- [[Movement Controller (BT)]]
- [[Pixhawk Interface]]
