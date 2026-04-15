---
tags:
  - package
  - ros2
type: package
---

# core_behavior_tree

> **Autonomous mission state machine using py_trees.**  
> Builds and ticks a full behavior tree that drives the ROV/ASV through mission phases — from initial descent and dock exit, through task execution (buoy, passthrough, photo, box), back to docking and idle. Also provides a half-simulation node for rapid iteration.

---

## Key Modules

### `core_behavior_tree.mission_switch` — BehaviorTreeNode

| Class | Description |
|---|---|
| `BehaviorTreeNode` | Main ROS 2 node that owns the behavior tree. Subscribes to mission control topics, instantiates [[MissionTreeBuilder]], ticks the tree at a fixed rate, and publishes status back to [[core_gcs]]. |

---

### `core_behavior_tree.half_simul` — SimulationNode

| Class | Description |
|---|---|
| `SimulationNode` | Lightweight node that fakes sensor/detection data so the behavior tree can be tested without hardware or full Gazebo simulation. Publishes mock GPS, heading, and detection messages. |

---

### `core_behavior_tree.tree.mission_tree_builder` — MissionTreeBuilder

| Class | Description |
|---|---|
| `MissionTreeBuilder` | Fluent builder that constructs the root `py_trees.composites.Sequence` / `Selector` tree. Wires every mission behavior into the correct parent and sets up blackboard remappings. Call `.build() → py_trees.behaviour.Behaviour` to get the root. |

---

### `core_behavior_tree.behaviors.base_behavior` — BaseBehavior

| Class | Description |
|---|---|
| `BaseBehavior` | Abstract subclass of `py_trees.behaviour.Behaviour`. Injects the ROS 2 node reference, provides helpers for logging and blackboard access, and defines the contract (`initialise`, `update`, `terminate`) that all mission behaviors follow. |

---

### `core_behavior_tree.behaviors.mission.mission_behaviors`

| Class | Inherits | Description |
|---|---|---|
| `BaseExecution` | [[BaseBehavior]] | Parent for behaviors that **execute** a task — returns `SUCCESS` when done, `RUNNING` while in progress. |
| `BaseFallback` | [[BaseBehavior]] | Parent for behaviors that act as **fallback/recovery** — returns `FAILURE` to trigger parent selector, `SUCCESS` when recovery is complete. |

---

### Mission Behaviors

These are the leaf behaviors that implement individual mission phases. Each lives in its own module under `behaviors/mission/`.

| Behavior | Type | Purpose |
|---|---|---|
| `Initial` | Execution | Dive / descend from surface to operational depth. |
| `InitialDock` | Execution | Exit the starting dock and reach open water. |
| `Buoy` | Execution | Approach and tap the buoy target. |
| `Finding` | Fallback | Search pattern when no target is detected — sweeps heading. |
| `Unfinding` | Fallback | Lost-target recovery — widens search and re-centres. |
| `Passthrough` | Execution | Navigate through a gate / gate-like structure. |
| `Photo` | Execution | Position over target and capture a photo burst. |
| `Box` | Execution | Interact with the box task (grab / place). |
| `Reverse` | Fallback | Back away from obstacle or target on failure. |
| `Dock` | Execution | Return-to-dock approach using [[DockingController]]. |
| `Idle` | Execution | Loiter in place with zero throttle. |

---

### Tuning Behaviors

Utility behaviors used during development / field tuning.

| Behavior | Purpose |
|---|---|
| `Straight` | Drive forward at a fixed speed for calibration. |
| `Turn` | Rotate at a fixed angular rate for calibration. |
| `Go` | Combined straight + turn to reach a waypoint. |
| `Done` | Immediately returns `SUCCESS` — used to short-circuit branches during testing. |
| `Hardcode` | Apply hardcoded PWM values directly — bypasses all control logic. |
| `RecordSpeed` | Log actual speed vs. commanded speed for PID tuning. |
| `ManualLatLot` | Accept manual latitude/longitude override via ROS params. |

---

### Simulation Utilities

Helper nodes and publishers used by [[SimulationNode]] to fake sensor data — GPS, IMU heading, depth, and detection arrays.

---

## Entry Points

| Name | Callable | Description |
|---|---|---|
| `mission` | `core_behavior_tree.mission_switch:main` | Launch the full behavior tree node. |
| `simul` | `core_behavior_tree.half_simul:main` | Launch the half-simulation node. |

---

## ROS 2 Topics

### Subscribed

| Topic (from [[Topic]]) | Message Type (from [[core_msgs]]) | Purpose |
|---|---|---|
| `Mission` | `Mission` | Mission phase commands from GCS. |
| `AutoControl` | `AutoControl` | Autonomous mode toggle. |
| `KillSwitch` | `KillSwitch` | Emergency kill signal. |
| `Detection` | `Detection` | YOLO detection results from [[core_perception]]. |
| `Pixhawk` | `Pixhawk` | IMU / GPS telemetry from [[PixhawkController]]. |
| `MuxState` | `MuxState` | Active control channel feedback. |

### Published

| Topic (from [[Topic]]) | Message Type (from [[core_msgs]]) | Purpose |
|---|---|---|
| `Controller` | `Controller` | Movement commands to [[MovementController]]. |
| `Option` | `Option` | Current mission option / phase indicator to GCS. |
| `StateObject` | `StateObject` | Tree state debug info. |

---

## Dependencies

| Dependency | Purpose |
|---|---|
| `rclpy` | Python ROS 2 client library |
| `py_trees` | Behavior tree framework |
| `core` | [[ParameterBlackboard]], [[Topic]], [[Param]], mission math |
| `core_msgs` | Custom ROS 2 message definitions |
| `std_msgs` | Standard message types |

---

## Related Notes

- [[core]] — provides [[ParameterBlackboard]], [[Topic]], [[Param]], [[MissionStatus]], [[BT]], [[DockingController]], [[FindMode]]
- [[core_msgs]] — message types for `Mission`, `AutoControl`, `Detection`, `Controller`, etc.
- [[core_control]] — [[MovementController]] receives commands published by the tree
- [[core_perception]] — [[ObjectDetector]] / [[CameraController]] produce `Detection` messages consumed by `Finding`/`Unfinding`
- [[core_gcs]] — GCS sends `Mission` commands and receives `Option` status
