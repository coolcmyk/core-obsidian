---
tags:
  - class
  - BehaviorTreeNode
  - core_behavior_tree
  - ROS2-node
  - behavior-tree
  - py_trees
type: class
---

# BehaviorTreeNode

> [!info] Package & Location
> **Package:** `core_behavior_tree.core_behavior_tree`
> **File:** `core_behavior_tree/core_behavior_tree/mission_switch.py`

## Purpose

Main behavior tree (BT) ROS2 node responsible for building and ticking the mission decision tree at 10 Hz. Orchestrates all mission logic by evaluating sensor inputs and transitioning between mission states using the `py_trees` library.

## ROS2 Node

- **Node name:** `"behavior_tree_node"`
- **Tick rate:** 10 Hz
- **Executor:** `MultiThreadedExecutor` (enables concurrent topic callbacks + BT ticks)

## Architecture

```
┌──────────────────────────────────────────┐
│         BehaviorTreeNode (10 Hz)         │
│                                          │
│   ┌──────────────────────────────────┐   │
│   │   MissionTreeBuilder             │   │
│   │   ┌────────────────────────────┐ │   │
│   │   │  Root (Parallel)           │ │   │
│   │   │  └─ Tasks (Selector)       │ │   │
│   │   │     ├─ Reverse Sequence    │ │   │
│   │   │     ├─ Buoy Sequence       │ │   │
│   │   │     ├─ Finding Sequence    │ │   │
│   │   │     ├─ Photo Sequence      │ │   │
│   │   │     ├─ Unfinding Sequence  │ │   │
│   │   │     └─ Box Sequence        │ │   │
│   │   └────────────────────────────┘ │   │
│   └──────────────────────────────────┘   │
└──────────────────────────────────────────┘
```

## Key Behavior

1. **Build**: Calls [[MissionTreeBuilder]] to construct the full behavior tree from the missions config
2. **Setup**: Runs `tree.setup()` to initialize all BT nodes
3. **Tick**: Executes `tree.tick()` at 10 Hz, evaluating the tree from root to leaves
4. **Transition**: Selector nodes pick the highest-priority mission that returns `RUNNING` or `SUCCESS`
5. **Publish**: Broadcasts current mission state on the `mission` topic

## Mission Priority (per MISSIONS_CONFIG)

Missions in `perception` config order (highest priority first):
1. **Reverse** — Egress from dock
2. **Buoy** — Navigate buoy gate
3. **Finding** — Search/locate target
4. **Photo** — Approach and photograph target
5. **Unfinding** — Depart from target after photo
6. **Box** — Locate and identify colored boxes

## Related Notes

- [[MissionTreeBuilder]] — Builds the py_trees structure
- [[MovementController]] — Receives mission-influenced control commands
- [[CameraController]] — Provides detection state to BT leaves
- [[FindMode]] — Determines search heading for finding missions
- [[ParameterBlackboard]] — Provides initial configuration to BT