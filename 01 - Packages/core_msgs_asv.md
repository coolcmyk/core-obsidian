---
tags:
  - package
  - ros2
type: package
---

# core_msgs_asv

> **13 custom ROS 2 message definitions for the ASV (Autonomous Surface Vehicle) variant.**  
> Functionally identical to [[core_msgs]] with one critical difference: the `Controller.msg` is simplified because the ASV has no depth or lateral control — only a single scalar throttle/rudder channel.

---

## Message Definitions

All 13 messages are the same as [[core_msgs]] **except** for `Controller.msg`:

### Controller.msg (ASV variant)

| Field | Type | Description |
|---|---|---|
| `data` | `uint8` | Combined throttle/rudder command. Encoded as a single byte — the ASV motor controller interprets this as a speed + direction pair. |

> **Diff from ROV ([[core_msgs]]):** The ROV `Controller.msg` has five float fields (`x`, `y`, `linear_y`, `angular_z`, `yaw`). The ASV variant collapses these to a single `uint8 data` because the surface vehicle only needs forward thrust and a rudder angle.

### All Other Messages

`AutoControl`, `Camera`, `Config`, `Detection`, `KillSwitch`, `Mission`, `MuxState`, `ObjectCount`, `Option`, `Pixhawk`, `Pwm`, `StateObject` — identical to [[core_msgs]]. See that note for full field documentation.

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
| `std_msgs` | Base message types |

---

## When to Use core_msgs vs core_msgs_asv

| Vehicle | Package | Reason |
|---|---|---|
| ROV (underwater) | [[core_msgs]] | Needs `x`, `y`, `linear_y`, `angular_z`, `yaw` for 6-DOF control. |
| ASV (surface) | `core_msgs_asv` | Only needs scalar throttle; `uint8 data` simplifies the control pipeline. |

The [[core_launcher]] `launcher.py` selects which messages package is included based on the `vehicle` launch argument.

---

## Related Notes

- [[core_msgs]] — ROV variant with full `Controller.msg`
- [[core_control]] — [[MovementController]] interprets `Controller.msg` fields
- [[core_behavior_tree]] — publishes `Controller` messages; must match the vehicle variant
