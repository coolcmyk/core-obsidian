---
tags:
  - package
  - ros2
type: package
---

# core_gcs

> **WebSocket GCS server bridging ROS 2 to browser.**  
> Runs a Python WebSocket server alongside a ROS 2 node. The browser-based Ground Control Station connects over `ws://0.0.0.0:8000` to receive telemetry (GPS, heading, detections, mission status) and send commands (mission select, kill switch, mode change). Also ships mock publisher nodes for development without hardware.

---

## Key Modules

### `core_gcs.gcs` — Gcs

| Class | Description |
|---|---|
| `Gcs` | Dual-thread application: one thread spins the ROS 2 node (subscribes to all telemetry topics, publishes command topics), the other runs the **asyncio** WebSocket server. Incoming JSON messages are parsed and dispatched to the appropriate ROS 2 publisher; outgoing telemetry is serialised to JSON and broadcast to all connected clients. |

**WebSocket Protocol (JSON):**

| Direction | Key Fields | Description |
|---|---|---|
| Client → Server | `{"type": "mission", "value": "buoy"}` | Select next mission phase. |
| Client → Server | `{"type": "kill", "value": true/false}` | Arm / disarm kill switch. |
| Client → Server | `{"type": "pxmode", "value": "MANUAL"}` | Change [[PxMode]]. |
| Client → Server | `{"type": "controller", "x": 0.5, "y": 0.0, "angular_z": 0.1}` | Manual joystick input. |
| Server → Client | `{"type": "pixhawk", "lat": ..., "lon": ..., "heading": ...}` | Telemetry broadcast. |
| Server → Client | `{"type": "detection", "objects": [...]}` | Detection array. |
| Server → Client | `{"type": "mission_status", "status": "RUNNING"}` | Mission lifecycle. |
| Server → Client | `{"type": "option", "phase": "buoy"}` | Current mission phase. |

---

### `core_gcs.mock.mock_mission` — MockPublish

| Class | Description |
|---|---|
| `MockPublish` | Publishes a cycling sequence of `Mission` messages at 1 Hz so the GCS UI can be tested without the behavior tree running. |

---

### `core_gcs.mock.mock_pixhawk` — MockPixhawkPublisher

| Class | Description |
|---|---|
| `MockPixhawkPublisher` | Publishes fake `Pixhawk` messages with slowly-varying lat/lon/heading/depth values. Simulates a vehicle drifting in a small circle. |

---

### `core_gcs.mock.mock_pxmode` — MockPxModePublisher

| Class | Description |
|---|---|
| `MockPxModePublisher` | Publishes alternating `Pixhawk` mode values ([[PxMode]]) to test the mode indicator in the GCS UI. |

---

### `core_gcs.mock.mock_trial` — MockPixhawkPublisher (zigzag)

| Class | Description |
|---|---|
| `MockPixhawkPublisher` | Variant of the pixhawk mock that drives a zigzag path instead of a circle — useful for testing waypoint-following and heading-hold displays. |

---

## Entry Points

| Name | Callable | Description |
|---|---|---|
| `gcs` | `core_gcs.gcs:main` | Launch the WebSocket + ROS 2 GCS bridge. |
| `mock_mission` | `core_gcs.mock.mock_mission:main` | Mock mission publisher. |
| `mock_pixhawk` | `core_gcs.mock.mock_pixhawk:main` | Mock GPS/IMU publisher (circle). |
| `mock_pxmode` | `core_gcs.mock.mock_pxmode:main` | Mock mode publisher. |
| `mock_trial` | `core_gcs.mock.mock_trial:main` | Mock GPS/IMU publisher (zigzag). |

---

## ROS 2 Topics

### Subscribed (Gcs → WebSocket broadcast)

| Topic | Message Type | Purpose |
|---|---|---|
| `Pixhawk` | `Pixhawk` | GPS / IMU telemetry. |
| `Detection` | `Detection` | YOLO detection results. |
| `Mission` | `Mission` | Current mission status. |
| `Option` | `Option` | Active mission phase. |
| `MuxState` | `MuxState` | Control channel state. |
| `KillSwitch` | `KillSwitch` | Kill switch status. |
| `AutoControl` | `AutoControl` | Auto mode status. |

### Published (WebSocket → ROS 2)

| Topic | Message Type | Purpose |
|---|---|---|
| `Mission` | `Mission` | Mission phase selection from UI. |
| `KillSwitch` | `KillSwitch` | Kill command from UI. |
| `Controller` | `Controller` | Manual joystick input from UI. |
| `AutoControl` | `AutoControl` | Mode toggle from UI. |

---

## Network

| Endpoint | Protocol | Purpose |
|---|---|---|
| `ws://0.0.0.0:8000` | WebSocket | Browser client connection. |

---

## Dependencies

| Dependency | Purpose |
|---|---|
| `rclpy` | Python ROS 2 client library |
| `websockets` | Async WebSocket server |
| `core` | [[Topic]], [[Param]], [[MissionStatus]], [[PxMode]] |
| `core_msgs` | Custom message definitions |

---

## Related Notes

- [[core]] — provides [[Topic]], [[MissionStatus]], [[PxMode]]
- [[core_msgs]] — message types for all ROS 2 communication
- [[core_behavior_tree]] — receives `Mission` commands, sends `Option` status
- [[core_control]] — [[PixhawkController]] publishes telemetry consumed here; receives `Controller` commands
- [[core_perception]] — `Detection` messages forwarded to browser
