---
tags:
  - class
  - MissionTreeBuilder
  - core_behavior_tree
  - behavior-tree
  - py_trees
type: class
---

# MissionTreeBuilder

> [!info] Package & Location
> **Package:** `core_behavior_tree.core_behavior_tree.tree`
> **File:** `core_behavior_tree/core_behavior_tree/tree/mission_tree_builder.py`

## Purpose

Constructs the py_trees behavior tree that governs autonomous mission execution. Defines the tree structure (parallel root → selector tasks → mission sequences) and registers all mission-specific BT nodes.

## Active MISSIONS_CONFIG

The perception missions config defines the following missions in priority order:

| Order | Mission    | Description                           |
| ----- | ---------- | -------------------------------------- |
| 1     | Reverse    | Egress/reverse from starting dock     |
| 2     | Buoy       | Navigate through buoy gate             |
| 3     | Finding    | Search pattern to locate target        |
| 4     | Photo      | Approach and photograph detection      |
| 5     | Unfinding  | Depart from target after photograph   |
| 6     | Box        | Locate and identify colored boxes     |

## Tree Structure

```
Root (Parallel, SuccessOnAll)
 └── Tasks (Selector)
      ├── Mission: Reverse (Sequence)
      │    ├── Condition: is_reverse?
      │    └── Action: execute_reverse
      ├── Mission: Buoy (Sequence)
      │    ├── Condition: is_buoy?
      │    └── Action: execute_buoy
      ├── Mission: Finding (Sequence)
      │    ├── Condition: is_finding?
      │    ├── Action: find_mode (set heading)
      │    └── Action: search_for_target
      ├── Mission: Photo (Sequence)
      │    ├── Condition: is_photo?
      │    └── Action: approach_and_capture
      ├── Mission: Unfinding (Sequence)
      │    ├── Condition: is_unfinding?
      │    └── Action: depart_from_target
      └── Mission: Box (Sequence)
           ├── Condition: is_box?
           └── Action: detect_and_classify_box
```

### Node Types

- **Root** (`Parallel`, `SuccessOnAll`): All children must succeed for the tree to report SUCCESS
- **Tasks** (`Selector`): Runs children in order; returns on first SUCCESS or RUNNING
- **Mission Sequences** (`Sequence`): All children must succeed in order for the mission to complete

## Construction Methods

### `build_tree() -> py_trees.BehaviourTree`

Main entry point. Creates the root node, builds all mission subtrees, and returns a complete `BehaviourTree` object.

### `create_mission(mission_name, ...) -> py_trees.composites.Sequence`

Creates a single mission sub-tree with:
- A **condition node** that checks if this mission is active
- **Action nodes** that execute the mission steps

### `register_conditions()`

Registers all BT condition nodes that read from the blackboard and sensor topics.

### `register_actions()`

Registers all BT action nodes that send commands to controllers.

## Blackboard Variables

The py_trees blackboard stores mission state:

| Variable        | Type    | Description                        |
| --------------- | ------- | ----------------------------------- |
| `mission_type`  | string  | Current active mission              |
| `arena`         | string  | Current arena identifier            |
| `detected`      | bool    | Whether target is detected          |
| `docking`       | bool    | Whether docking is active           |

## Related Notes

- [[BehaviorTreeNode]] — ROS2 node that ticks this tree
- [[FindMode]] — Used in Finding mission to determine search heading
- [[ObjectDetector]] — Provides `detected` state to BT conditions
- [[DockingController]] — Invoked during photo/docking missions
- [[FrameCounter]] — Used for detection debounce in BT actions