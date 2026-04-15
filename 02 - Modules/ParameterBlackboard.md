---
tags:
  - class
  - ParameterBlackboard
  - core
  - ROS2-node
  - parameters
  - configuration
type: class
---

# ParameterBlackboard

> [!info] Package & Location
> **Package:** `core.core`
> **File:** `core/core/param.py`

## Purpose

ROS2 node that publishes initial runtime configuration parameters to the system. Acts as a centralized parameter server — all other nodes subscribe to these topics to receive their configuration (arena, speeds, mission type). Also subscribes to its own topics to allow dynamic reconfiguration.

## ROS2 Node

- **Node name:** `"parameter_blackboard"`

## Published Topics

| Topic          | Message Type | Description                       |
| -------------- | ------------ | --------------------------------- |
| `arena`        | `String`     | Current arena identifier          |
| `st_speed`     | `Float64`    | Straight-line speed parameter     |
| `tn_speed`     | `Float64`    | Turning speed parameter           |
| `mission_type` | `String`     | Current mission type/state        |

All published topics use `TRANSIENT_LOCAL` durability (via [[TopicFactory]]), ensuring late-joining subscribers receive the last published value.

## Subscribed Topics

| Topic          | Message Type | Description                              |
| -------------- | ------------ | ---------------------------------------- |
| `arena`        | `String`     | Self-subscribed for dynamic updates       |
| `st_speed`     | `Float64`    | Self-subscribed for dynamic updates       |
| `tn_speed`     | `Float64`    | Self-subscribed for dynamic updates       |
| `mission_type` | `String`     | Self-subscribed for dynamic updates       |

## Key Behavior

1. On startup, publishes initial parameter values read from ROS2 node parameters or defaults
2. Self-subscribes to all parameter topics — if an external node publishes a new value (e.g., from GCS or parameter update), the blackboard stores it and re-broadcasts
3. All topics are latched (TRANSIENT_LOCAL), so any node that subscribes after startup still receives the current values

## Architecture

```
┌─────────────────────────────────────────────┐
│          ParameterBlackboard                │
│                                             │
│  Initial Values ──► Publish (latched) ──►  │
│       arena: "A"                             │
│       st_speed: 50.0                         │
│       tn_speed: 200.0                        │
│       mission_type: "finding"                │
│                                             │
│  Self-subscribe ◄── External Updates ────  │
│       (GCS, BT, etc.)                       │
└─────────────────────────────────────────────┘
```

## Consumers

These nodes depend on ParameterBlackboard parameters:

- [[FindMode]] — Reads `arena` to determine search direction
- [[CameraController]] — Reads `arena` and `mission_type` to filter detections
- [[MovementController]] — Reads `st_speed` and `tn_speed` for autonomous control
- [[MissionTreeBuilder]] — Reads `mission_type` for BT construction

## Related Notes

- [[TopicFactory]] — Creates latched publishers/subscribers for this node
- [[BehaviorTreeNode]] — Consumes `mission_type` for tree evaluation
- [[Gcs]] — Can write parameter updates via WebSocket