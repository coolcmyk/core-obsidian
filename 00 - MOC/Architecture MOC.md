---
type: moc
tags: [moc, architecture]
---

# Architecture MOC

## System Overview

KKI-25 is an Autonomous Surface Vehicle built on **ROS2 Humble**. The system implements a full **perception-to-actuation pipeline**: YOLO-based vision detection → behavior tree mission control → PID motor control → hardware actuation, with a WebSocket GCS for monitoring.

## Dependency Graph

```
core_msgs / core_msgs_asv   (message definitions — no Python deps)
           |
           v
         core               (utilities, config, math, motor model, YOLO detector)
           |
    _______|______
   |    |    |    |
   v    v    v    v
 core   core   core   core
 _behavior  _control  _gcs  _perception
   _tree
           |
           v
     core_launcher       (meta-launch)
```

## Data Flow

```
                        ┌──────────────────┐
                        │  Pixhawk HW      │
                        │  (/dev/ttyUSB*)  │
                        └───────┬──────────┘
                                │ MAVLink
                        ┌───────▼──────────┐
                        │ PixhawkController │──→ /core/micon/pixhawk
                        │                  │──→ /core/heading_deg
                        └───────┬──────────┘──→ /core/motor/rc5,rc6
                                │                    /core/micon/pixhawk/mode
           ┌────────────────────┼────────────────────┐
           │                    │                     │
  ┌────────▼─────────┐ ┌───────▼──────────┐ ┌───────▼──────────┐
  │ MovementController │ │ ESPController    │ │ ChannelSimulator  │
  │ (50 Hz control)    │ │ (serial ESP32)   │ │ (keyboard mock)  │
  │                    │ │                  │ │                   │
  │→ yaw_effort       │ │→ kill_switch     │ │→ rc5, rc6, rc7   │
  │→ speed_effort     │ │→ battery levels  │ │→ pixhawk (mock)  │
  │→ error            │ │→ mux_state       │ │                   │
  └────────┬──────────┘ └──────────────────┘ └───────────────────┘
           │
  ┌────────▼──────────┐
  │ MotorController    │──→ /core/pwm (12 channels)
  │ (50 Hz)            │──→ /core/manual_yaw
  └────────┬──────────┘──→ /core/manual_speed
           │
  ┌────────▼──────────┐
  │ PWMController      │──→ MAVLink RC_CHANNELS_OVERRIDE
  │ (AUTO mode only)   │
  └───────────────────┘

  ┌───────────────────┐        ┌──────────────────┐
  │ CameraController   │        │ MovementSimulator  │
  │ (30 FPS YOLO)     │        │ (Pygame 2D)        │
  │                   │        │                    │
  │→ dsc, detected    │        │→ pixhawk (sim)     │
  │→ camera_processed │        │→ rc5 (sim)         │
  │→ green/blue_box   │        │← yaw/speed_effort  │
  └───────────────────┘        └────────────────────┘

  ┌───────────────────┐
  │ GCS (WebSocket)    │──→ ws://0.0.0.0:8000
  │ Sub: ALL topics    │    (browser telemetry)
  └───────────────────┘
```

## Behavior Tree Flow

See [[Behavior Tree]] for detailed mission sequence.

```
Root (Parallel, SuccessOnAll)
 └─ Tasks (Selector)
     └─ Mission Sequence (Sequence, memory)
         ├─ Mission1: Reverse (Execution + Fallback)
         ├─ Mission2: Buoy (Execution + Fallback)
         ├─ Mission3: Finding (Execution + Fallback)
         ├─ Mission4: Photo (Execution + Fallback)
         ├─ Mission5: Unfinding (Execution + Fallback)
         └─ Mission6: Box (Execution + Fallback)
```

## Launch Sequence

| Package | Nodes Launched | Launch Args |
|---------|---------------|------------|
| core | parameter_blackboard | — |
| core_perception | front_camera | track, conf_threshold |
| core_gcs | GCS | track |
| core_control | pixhawk_controller, esp_controller, pwm_controller, motor_controller | track, motor_speed, x_speed |
| core_behavior_tree | behavior_tree_node | — |

## Related
- [[Packages MOC]]
- [[Topic Registry]]
- [[Mission Sequence]]