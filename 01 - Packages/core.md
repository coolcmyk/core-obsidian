---
tags:
  - package
  - ros2
type: package
---

# core

> **Shared utilities consumed by every other package.**  
> The foundational library of the KKI-25 stack — every other workspace package depends on `core` for parameter management, mission math, perception helpers, motor abstractions, and configuration enums.

---

## Key Modules

### `core.param` — ParameterBlackboard

| Class | Description |
|---|---|
| `ParameterBlackboard` | Singleton-style ROS 2 node that exposes a centralised key-value store of runtime parameters. Other nodes read/write parameters through this shared blackboard, eliminating the need for ad-hoc ROS parameters everywhere. |

- **Entry point:** `param = core.param:main`

---

### `core.mission.gps_stuff`

| Function | Signature | Description |
|---|---|---|
| `haversine` | `(lat1, lon1, lat2, lon2) → float` | Great-circle distance in metres between two WGS-84 points. |
| `turner` | `(cur_lat, cur_lon, tgt_lat, tgt_lon, cur_heading) → float` | Returns the heading offset (degrees) the vehicle must turn to face the target. |
| `calc_dsc` | `(lat1, lon1, lat2, lon2) → float` | Distance-since-change — signed distance along the bearing. |
| `find_deg` | `(lat1, lon1, lat2, lon2) → float` | Bearing from point 1 → point 2 in degrees [0, 360). |

---

### `core.mission.docking`

| Class | Description |
|---|---|
| `DockingController` | Stateful helper that computes approach vectors for docking. Consumes current GPS pose and docking waypoint, outputs throttle/heading setpoints. |

---

### `core.mission.find_mode`

| Class | Description |
|---|---|
| `FindMode` | Determines which search / finding mode the vehicle should be in based on detection confidence and mission phase. |

---

### `core.mission.heading`

| Function | Signature | Description |
|---|---|---|
| `calc_dsc` | `(lat1, lon1, lat2, lon2) → float` | Heading-variant distance calculation. |
| `find_deg` | `(lat1, lon1, lat2, lon2) → float` | Bearing computation (mirrors `gps_stuff` but with different internal rounding). |

---

### `core.mission.frame_counter`

| Class | Description |
|---|---|
| `FrameCounter` | Rolling window frame counter used to rate-limit perception callbacks and compute FPS. |

---

### `core.perception.image.inference`

| Class | Description |
|---|---|
| `ObjectDetector` | Thin wrapper around **Ultralytics YOLO**. Loads a model at init, runs inference on a BGR frame, and returns a list of `Detection`-compatible dicts (class, confidence, bbox). |

---

### `core.utils.config`

This is the single source of truth for all enumeration types and configuration DTOs used across the stack.

| Class / Enum | Key Members | Description |
|---|---|---|
| `Topic` | class names mapping to ROS 2 topic strings | Canonical topic name registry — every node uses `Topic.X` instead of hard-coded strings. |
| `Param` | class names mapping to parameter name strings | Same idea for parameter names. |
| `TopicFactory` | `create(node, topic_cls) → Subscription/Publisher` | Factory that resolves a [[Topic]] descriptor into a properly-namespaced ROS 2 publisher or subscriber. |
| `ParamFactory` | `create(node, param_cls) → Parameter` | Factory that resolves a [[Param]] descriptor into a declared ROS 2 parameter. |
| `MissionStatus` | `IDLE`, `RUNNING`, `PAUSED`, `COMPLETED`, `ABORTED` | Mission lifecycle states. |
| `Channel` | `A`, `B`, `C`, `D`, `E`, `F`, `G`, `H` | PWM channel identifiers. |
| `SPEED` | `STOP`, `SLOW`, `MEDIUM`, `FAST`, `MAX` | Named speed setpoints. |
| `PxMode` | `MANUAL`, `STABILIZE`, `ALT_HOLD`, `AUTO`, `GUIDED`, `LOITER` | Pixhawk flight modes used by the vehicle. |
| `Direction` | `FORWARD`, `BACKWARD`, `LEFT`, `RIGHT`, `UP`, `DOWN` | Cardinal movement directions. |
| `Camera` | `FRONT`, `BOTTOM`, `BACK` | Camera selection enum. |
| `SETPOINT` | speed / heading constants | Numeric setpoint values for common manoeuvres. |
| `BT` | tick rate, timeout constants | Behavior-tree tuning constants. |
| `NodeConfig` | `name`, `namespace` | Small DTO for ROS 2 node naming. |
| `Tower` | `FRONT_LEFT`, `FRONT_RIGHT`, `BACK_LEFT`, `BACK_RIGHT` | Motor tower positions (thruster layout). |
| `MotorReverse` | per-tower booleans | Indicates which motors are physically reversed and need inverted PWM. |

---

### `core.utils.motor`

| Class | Description |
|---|---|
| `Motor` | Abstraction over a single thruster channel. Holds the assigned [[Channel]], direction multiplier (handles [[MotorReverse]]), and provides `set_speed(pct) → int` that returns the raw PWM value. |

---

### `core.utils.converter`

| Function | Signature | Description |
|---|---|---|
| `remoteStateToString` | `(state_int) → str` | Maps the integer remote-controller state code to a human-readable label. |

---

### `core.utils.device_fetching`

| Function | Signature | Description |
|---|---|---|
| `get_webcam_device_idx` | `(vendor_id, product_id) → int or None` | Walks `/dev/video*` via **pyudev** to find the V4L2 device index for a USB camera matching the given VID/PID. Returns `None` if not found. |

---

### `core.utils.factory`

Re-exports [[TopicFactory]] and [[ParamFactory]] from `utils.config` for convenience so imports stay short: `from core.utils.factory import TopicFactory, ParamFactory`.

---

## Entry Points

| Name | Callable | Description |
|---|---|---|
| `param` | `core.param:main` | Launches the [[ParameterBlackboard]] node. |

---

## ROS 2 Topics

The `core` package itself does **not** publish or subscribe directly (it provides utilities). However, the [[Topic]] and [[TopicFactory]] classes define the canonical topic names used by all other packages.

---

## Dependencies

| Dependency | Purpose |
|---|---|
| `rclpy` | Python ROS 2 client library |
| `std_msgs` | Standard message types |
| `py_trees` | Behavior tree framework (used by [[ParameterBlackboard]]) |
| `ultralytics` | YOLO inference (used by [[ObjectDetector]]) |
| `pyudev` | USB device enumeration (used by `get_webcam_device_idx`) |
| `pymavlink` | MAVLink communication (used in MAVLink-related utilities) |

---

## Related Notes

- [[core_behavior_tree]] — consumes [[ParameterBlackboard]], [[Topic]], [[Param]]
- [[core_control]] — consumes [[Motor]], [[Channel]], [[MotorReverse]], [[Topic]]
- [[core_perception]] — consumes [[ObjectDetector]], [[FrameCounter]], [[Camera]]
- [[core_msgs]] — message types referenced by [[Topic]] definitions
- [[core_gcs]] — consumes [[Topic]], [[MissionStatus]], [[PxMode]]
