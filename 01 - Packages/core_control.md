---
tags:
  - package
  - ros2
type: package
---

# core_control

> **Hardware interface and motor/movement control.**  
> The lowest layer in the stack — talks directly to PWM drivers, Pixhawk, and ESP32 microcontrollers. Provides high-level movement abstractions (`MovementController`) that the behavior tree and GCS drive via ROS 2 topics.

---

## Key Modules

### `core_control.motor_controller` — MotorController

| Class | Description |
|---|---|
| `MotorController` | ROS 2 node that manages individual thruster channels. Reads speed commands from the `Controller` topic, maps them through the [[Motor]] abstraction and [[MotorReverse]] table, and writes PWM values to the hardware driver. Handles spin-up ramping and failsafe zeroing. |

---

### `core_control.pwm_controller` — PWMController

| Class | Description |
|---|---|
| `PWMController` | Low-level I²C / Serial driver for PCA9685 (or similar) PWM boards. Exposes `set_pwm(channel, value)` and `set_pwm_freq(freq)`. Other controllers delegate raw actuator output here. |

---

### `core_control.pixhawk_controller` — PixhawkController

| Class | Description |
|---|---|
| `PixhawkController` | Bridges a **Pixhawk** flight controller to ROS 2 via **pymavlink**. Subscribes to MAVLink `HEARTBEAT`, `ATTITUDE`, `GLOBAL_POSITION_INT`, and `RC_CHANNELS` messages; republishes them as [[core_msgs]] `.Pixhawk` messages. Also handles mode changes ([[PxMode]]) and RC override injection. |

---

### `core_control.esp_controller` — ESPController

| Class | Description |
|---|---|
| `ESPController` | Serial driver for **ESP32** co-processor. Used for auxiliary sensor reading (depth, temperature, leak) and relay control (kill switch, lights). Communicates over UART with a simple text protocol via **pyserial**. |

---

### `core_control.pid_controller` — PIDController

| Class | Description |
|---|---|
| `PIDController` | Thin wrapper around the `simple_pid` library. Provides `update(setpoint, measurement, dt) → float` with anti-windup and output clamping. Used by [[MovementController]] for heading-hold and depth-hold. |

---

### `core_control.movement_controller` — MovementController

| Class | Description |
|---|---|
| `MovementController` | Central high-level movement node. Subscribes to `Controller` messages (linear_x, linear_y, angular_z, yaw) and translates them into per-thruster [[Motor]] commands via a kinematic mixing matrix. Integrates [[PIDController]] for closed-loop heading and depth control. Publishes its own telemetry for logging. |

**Inner Enums:**

| Enum | Values | Description |
|---|---|---|
| `KeyboardInput` | `W`, `A`, `S`, `D`, `Q`, `E`, `R`, `F`, `SPACE` | Keyboard-to-force mapping for manual driving mode. |
| `Waypoint` | (various) | Named waypoints used in semi-autonomous mode. |
| `Gcs` | `IDLE`, `MANUAL`, `AUTO`, `KILL` | GCS control mode identifiers. |
| `RecordingState` | `IDLE`, `RECORDING`, `STOPPED` | Telemetry recording lifecycle. |

---

### `core_control.channel_simulator` — ChannelSimulator

| Class | Description |
|---|---|
| `ChannelSimulator` | Simulates the 8-channel PWM output when no hardware is present. Intercepts `set_pwm` calls and publishes simulated channel states as `Pwm` messages for inspection in rqt / GCS. |

**Inner Enum:**

| Enum | Values |
|---|---|
| `ChannelState` | `NEUTRAL`, `FORWARD`, `REVERSE` |

---

### `core_control.movement_simulator` — MovementSimulatorNode

| Class | Description |
|---|---|
| `MovementSimulatorNode` | Full 2D kinematic simulator. Subscribes to `Controller` commands, applies a simple rigid-body `Vehicle` model, and publishes fake GPS + IMU messages so the rest of the stack can run without real hardware. |

**Inner Class:**

| Class | Description |
|---|---|
| `Vehicle` | State container — holds x, y, heading, speed, angular_velocity. Integrates forces each tick with basic drag. |

---

## Entry Points

| Name | Callable | Description |
|---|---|---|
| `motor_controller` | `core_control.motor_controller:main` | Motor/thruster control node. |
| `pixhawk_controller` | `core_control.pixhawk_controller:main` | Pixhawk MAVLink bridge. |
| `esp_controller` | `core_control.esp_controller:main` | ESP32 serial bridge. |
| `pwm_controller` | `core_control.pwm_controller:main` | Raw PWM driver node. |
| `movement_controller` | `core_control.movement_controller:main` | High-level movement + PID node. |
| `channel_simulator` | `core_control.channel_simulator:main` | Simulated PWM output. |
| `movement_simulator` | `core_control.movement_simulator:main` | 2D kinematic movement simulator. |

---

## ROS 2 Topics

### Subscribed

| Topic | Message Type | Consumer | Purpose |
|---|---|---|---|
| `Controller` | `Controller` | [[MovementController]] | Movement commands from BT / GCS. |
| `KillSwitch` | `KillSwitch` | [[MotorController]] | Emergency stop. |
| `AutoControl` | `AutoControl` | [[MovementController]] | Toggle autonomous mode. |

### Published

| Topic | Message Type | Publisher | Purpose |
|---|---|---|---|
| `Pixhawk` | `Pixhawk` | [[PixhawkController]] | IMU + GPS telemetry. |
| `Pwm` | `Pwm` | [[ChannelSimulator]] | Simulated channel values. |
| `MuxState` | `MuxState` | [[MovementController]] | Active control channel indicator. |

---

## Dependencies

| Dependency | Purpose |
|---|---|
| `rclpy` | Python ROS 2 client library |
| `core` | [[Motor]], [[Channel]], [[MotorReverse]], [[Topic]], [[Param]], [[PxMode]], [[Speed]] |
| `core_msgs` | Custom message definitions (`Controller`, `Pixhawk`, `Pwm`, `KillSwitch`, etc.) |
| `pymavlink` | MAVLink serial protocol for Pixhawk |
| `pyserial` | Serial communication for ESP32 |
| `simple_pid` | PID control loop implementation |

---

## Related Notes

- [[core]] — provides [[Motor]], [[Channel]], [[MotorReverse]], [[PxMode]], [[Topic]], [[SPEED]]
- [[core_msgs]] — `Controller`, `Pixhawk`, `Pwm`, `KillSwitch`, `MuxState`, `AutoControl`
- [[core_behavior_tree]] — publishes `Controller` commands consumed by [[MovementController]]
- [[core_gcs]] — sends manual control and kill-switch commands
