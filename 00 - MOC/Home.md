---
type: moc
tags: [moc, home]
---

# KKI-25 Second Brain

> Autonomous Surface Vehicle — ROS2 Humble Robotics Project

## Quick Navigation

### Architecture
- [[Architecture MOC]] — System architecture, data flow, node graph
- [[Packages MOC]] — All 8 ROS2 packages
- [[Messages MOC]] — Custom message definitions

### Packages
- [[core]] — Foundation library (topics, motor, GPS, YOLO)
- [[core_behavior_tree]] — Behavior tree mission state machine
- [[core_control]] — Hardware interface & motor control
- [[core_gcs]] — Ground Control Station (WebSocket)
- [[core_launcher]] — System-wide launch orchestrator
- [[core_msgs]] — Message definitions (ROV variant)
- [[core_msgs_asv]] — Message definitions (ASV variant)
- [[core_perception]] — Vision & detection pipeline

### Key Classes
- [[ObjectDetector]] — YOLO inference engine
- [[DockingController]] — GPS-based PID docking
- [[Motor]] — Differential-drive PWM motor model
- [[TopicFactory]] / [[ParamFactory]] — ROS2 topic/param registry
- [[MovementController]] — High-level movement state machine
- [[CameraController]] — Dual-camera YOLO perception node

### Key Concepts
- [[Behavior Tree]] — Mission state machine design
- [[Topic Registry]] — Full ROS2 topic map
- [[PWM Motor Model]] — Control effort → PWM conversion
- [[Mission Sequence]] — Autonomous mission phases
- [[Pixhawk Interface]] — MAVLink communication