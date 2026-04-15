---
type: moc
tags: [moc, packages]
---

# Packages MOC

All ROS2 packages in the KKI-25 workspace.

## Runtime Packages

| Package | Description | Key Types | Note |
|---------|------------|-----------|------|
| [[core]] | Foundation library | `TopicFactory`, `Motor`, `DockingController`, `ObjectDetector` | Shared by all others |
| [[core_behavior_tree]] | Behavior tree missions | `BehaviorTreeNode`, `MissionTreeBuilder`, `BaseExecution` | State machine |
| [[core_control]] | Hardware & motor control | `MovementController`, `PIDController`, `PixhawkController` | MAVLink + serial |
| [[core_gcs]] | Ground Control Station | `Gcs` | WebSocket server |
| [[core_perception]] | Vision pipeline | `CameraController` | YOLO TensorRT |

## Message Packages

| Package | Description | Difference |
|---------|------------|-----------|
| [[core_msgs]] | ROV message types | Full `Controller.msg` with motion fields |
| [[core_msgs_asv]] | ASV message types | Simplified `Controller.msg` (data only) |

## Meta Package

| Package | Description |
|---------|------------|
| [[core_launcher]] | Top-level launch orchestrator |

## Dependency Graph

```
core_msgs ──→ core ──→ core_behavior_tree
                  ├──→ core_control
                  ├──→ core_gcs
                  └──→ core_perception
                                    └──→ core_launcher (includes all)
```

## Related
- [[Architecture MOC]]
- [[Messages MOC]]