---
tags:
  - package
  - ros2
type: package
---

# core_msgs

> **13 custom ROS 2 message definitions for the ROV variant.**  
> Built with `ament_cmake` + `rosidl_default_generators`. Every other package in the workspace depends on these types for inter-node communication.

---

## Message Definitions

### AutoControl.msg

| Field | Type | Description |
|---|---|---|
| `data` | `bool` | `True` = autonomous mode engaged, `False` = manual. |

---

### Camera.msg

| Field | Type | Description |
|---|---|---|
| `data` | `uint8` | Active camera index — maps to [[Camera]] enum (`0=FRONT`, `1=BOTTOM`, `2=BACK`). |

---

### Config.msg

| Field | Type | Description |
|---|---|---|
| `key` | `string` | Configuration key name. |
| `value` | `string` | Configuration value (serialised as string). |

---

### Controller.msg

| Field | Type | Description |
|---|---|---|
| `x` | `float32` | Forward/backward thrust component. |
| `y` | `float32` | Lateral thrust component (strafe). |
| `linear_y` | `float32` | Vertical thrust component (depth). |
| `angular_z` | `float32` | Yaw rate command. |
| `yaw` | `float32` | Absolute yaw setpoint (used by PID heading-hold). |

> **Note:** The ASV variant ([[core_msgs_asv]]) replaces these fields with a single `uint8 data` field.

---

### Detection.msg

| Field | Type | Description |
|---|---|---|
| `class_name` | `string` | YOLO class label. |
| `confidence` | `float32` | Detection confidence [0, 1]. |
| `x` | `float32` | Bounding-box centre x (pixels). |
| `y` | `float32` | Bounding-box centre y (pixels). |
| `width` | `float32` | Bounding-box width (pixels). |
| `height` | `float32` | Bounding-box height (pixels). |

---

### KillSwitch.msg

| Field | Type | Description |
|---|---|---|
| `data` | `bool` | `True` = kill (all motors zeroed), `False` = armed. |

---

### Mission.msg

| Field | Type | Description |
|---|---|---|
| `data` | `uint8` | Mission phase index — maps to [[MissionStatus]] or behavior tree phase enum. |

---

### MuxState.msg

| Field | Type | Description |
|---|---|---|
| `data` | `uint8` | Active control multiplexer channel (identifies which source currently drives the vehicle). |

---

### ObjectCount.msg

| Field | Type | Description |
|---|---|---|
| `data` | `uint8` | Number of detected objects in the current frame. |

---

### Option.msg

| Field | Type | Description |
|---|---|---|
| `data` | `uint8` | Current mission option / phase identifier broadcast to [[core_gcs]]. |

---

### Pixhawk.msg

| Field | Type | Description |
|---|---|---|
| `lat` | `float64` | Latitude (degrees). |
| `lon` | `float64` | Longitude (degrees). |
| `heading` | `float32` | Compass heading (degrees, 0–360). |
| `depth` | `float32` | Depth below surface (metres). |
| `armed` | `bool` | Pixhawk armed state. |
| `mode` | `uint8` | Current [[PxMode]]. |

---

### Pwm.msg

| Field | Type | Description |
|---|---|---|
| `channel` | `uint8` | [[Channel]] index (0–7). |
| `value` | `uint16` | Raw PWM value (typically 1100–1900 µs). |

---

### StateObject.msg

| Field | Type | Description |
|---|---|---|
| `name` | `string` | Behavior tree node name. |
| `status` | `uint8` | py_trees status (`0=INVALID`, `1=RUNNING`, `2=SUCCESS`, `3=FAILURE`). |

---

## Build Configuration

| Property | Value |
|---|---|
| Build type | `ament_cmake` |
| Generator | `rosidl_default_generators` |
| ROS 2 interface packages | `rosidl_default_runtime` |

---

## Dependencies

| Dependency | Purpose |
|---|---|
| `rosidl_default_generators` | Generates Python/C++ bindings from `.msg` files |
| `rosidl_default_runtime` | Runtime support for generated messages |
| `std_msgs` | Base message types (Header, etc.) |

---

## Related Notes

- [[core_msgs_asv]] — ASV variant; identical except `Controller.msg` has only `uint8 data`
- [[core]] — [[Topic]] and [[Param]] registries reference these message types
- [[core_control]] — publishes `Pixhawk`, `Pwm`, `MuxState`; subscribes to `Controller`, `KillSwitch`
- [[core_behavior_tree]] — publishes `Controller`, `Option`, `StateObject`; subscribes to `Detection`, `Pixhawk`, `Mission`
- [[core_perception]] — publishes `Detection`, `ObjectCount`
- [[core_gcs]] — bridges all message types to WebSocket JSON
