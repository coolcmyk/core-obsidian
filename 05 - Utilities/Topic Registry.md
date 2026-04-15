---
tags:
  - ros2
  - topics
  - reference
type: utility
---

# Topic Registry

**Package**: [[core_behavior_tree]]
**File**: `config.py`

## Overview

All ROS2 topics used by the KKI-25 system are defined as constants in the `Topic` class in `config.py`. Topics use a hierarchical naming convention under the `/core/`, `/motor_controller/`, `/asv/`, and `/docking/` namespaces.

## Topic Table

### Core Topics

| Name | Constant | ROS2 Path | Msg Type | Used By |
|------|----------|-----------|----------|---------|
| arena | `Topic.arena` | `/core/arena` | `String` | ParameterBlackboard, behaviors |
| mission | `Topic.mission` | `/core/mission/current` | `UInt8` | behaviors |
| mission_type | `Topic.mission_type` | `/core/mission/type` | `String` | ParameterBlackboard |
| heading_deg | `Topic.heading_deg` | `/core/heading_deg` | `Float64` | PixhawkController → behaviors |
| initial_heading | `Topic.initial_heading` | `/core/initial/heading` | `Float64` | [[Initial Behavior]] |
| recorded_path | `Topic.recorded_path` | `/core/recorded_path` | `String` | Movement recording |
| manual_yaw | `Topic.manual_yaw` | `/core/manual_yaw` | `Float64` | Keyboard control |
| manual_speed | `Topic.manual_speed` | `/core/manual_speed` | `Float64` | Keyboard control |
| kill_switch | `Topic.kill_switch` | `/core/kill_switch` | `KillSwitch` | ESPController |
| mux_state | `Topic.mux_state` | `/core/mux_state` | `UInt8` | ESPController |

### Motor Topics

| Name | Constant | ROS2 Path | Msg Type | Used By |
|------|----------|-----------|----------|---------|
| yaw_effort | `Topic.yaw_effort` | `/core/motor/yaw_effort` | `Float64` | behaviors → MotorController |
| speed_effort | `Topic.speed_effort` | `/core/motor/speed_effort` | `Float64` | behaviors → MotorController |
| st_speed | `Topic.st_speed` | `/motor_controller/x_speed` | `Float64` | MotorController |
| tn_speed | `Topic.tn_speed` | `/motor_controller/motor_speed` | `Float64` | MotorController |
| pwm | `Topic.pwm` | `/core/pwm` | `Pwm` | MotorController → PWMController |
| rc5 | `Topic.rc5` | `/core/motor/rc5` | `Float64` | PixhawkController |
| rc6 | `Topic.rc6` | `/core/motor/rc6` | `Float64` | PixhawkController |
| rc7 | `Topic.rc7` | `/core/motor/rc7` | `Float64` | ChannelSimulator |

### Vision Topics

| Name | Constant | ROS2 Path | Msg Type | Used By |
|------|----------|-----------|----------|---------|
| dsc | `Topic.dsc` | `/core/vision/image/dsc` | `Float64` | CameraController → behaviors |
| detected | `Topic.detected` | `/core/vision/image/detected` | `Bool` | CameraController → behaviors |
| camera_processed | `Topic.camera_processed` | `/asv/vision/camera/processed` | `String` | CameraController → GCS |
| image_green_box | `Topic.image_green_box` | `/asv/vision/image/show_green` | `String` | GCS display |
| image_blue_box | `Topic.image_blue_box` | `/asv/vision/image/show_blue` | `String` | GCS display |
| green_box_encoded | `Topic.green_box_encoded` | `/asv/vision/image/green` | `String` | [[Photo Behavior]] |
| blue_box_encoded | `Topic.blue_box_encoded` | `/asv/vision/image/blue` | `String` | [[Photo Behavior]] |

### Docking Topics

| Name | Constant | ROS2 Path | Msg Type | Used By |
|------|----------|-----------|----------|---------|
| dock_lat | `Topic.dock_lat` | `/docking/target_latitude` | `Float64` | DockingController, [[Docking Behavior]] |
| dock_lon | `Topic.dock_lon` | `/docking/target_longitude` | `Float64` | DockingController, [[Docking Behavior]] |

### Pixhawk Topics

| Name | Constant | ROS2 Path | Msg Type | Used By |
|------|----------|-----------|----------|---------|
| pixhawk | `Topic.pixhawk` | `/core/micon/pixhawk` | `Pixhawk` | PixhawkController |
| pxmode | `Topic.pxmode` | `/core/micon/pixhawk/mode` | `String` | PixhawkController |

### Battery Topics

| Name | Constant | ROS2 Path | Msg Type | Used By |
|------|----------|-----------|----------|---------|
| jetson_batt | `Topic.jetson_batt` | `/core/battery/jetson` | `UInt16` | ESPController |
| motor_batt | `Topic.motor_batt` | `/core/battery/motor` | `UInt16` | ESPController |

### Tuning Topics

| Name | Constant | ROS2 Path | Msg Type | Used By |
|------|----------|-----------|----------|---------|
| tuning_mission | `Topic.tuning_mission` | `/core/tuning/mission` | `UInt8` | Tuning behaviors |
| tuning_effort_st | `Topic.tuning_effort_st` | `/core/tuning/effort/st` | `Float64` | Tuning behaviors |
| tuning_effort_tn | `Topic.tuning_effort_tn` | `/core/tuning/effort/tn` | `Float64` | Tuning behaviors |

## Cross-References

- [[Behavior Tree]]
- [[PWM Motor Model]]
- [[Pixhawk Interface]]
- [[Movement Controller (BT)]]
