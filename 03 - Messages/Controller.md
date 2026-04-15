---
tags:
  - message
  - ros2-msg
type: message
---

# Controller

> Carries manual controller input (joystick / gamepad) state.  
> **This is the only message that differs between ROV and ASV packages.**

## Package

- [[core_msgs]] — full version with joystick axes
- [[core_msgs_asv]] — minimal version (data only)

## ROV vs ASV Difference

| Field | ROV ([[core_msgs]]) | ASV ([[core_msgs_asv]]) |
|-------|---------------------|-------------------------|
| x | float32 | **absent** |
| y | float32 | **absent** |
| linear_y | float32 | **absent** |
| angular_z | float32 | **absent** |
| yaw | float32 | **absent** |
| data | uint8 | uint8 |

> The ASV variant strips all analog joystick fields, keeping only the discrete `data` (IDLE / KILL / UNKILL).

## Constants

| Name | Value |
|------|-------|
| IDLE | 0 |
| UNKILL | 1 |
| KILL | 2 |

## Fields (ROV — [[core_msgs]])

| Field | Type | Description |
|-------|------|-------------|
| x | float32 | Joystick X axis |
| y | float32 | Joystick Y axis |
| linear_y | float32 | Linear-Y velocity demand |
| angular_z | float32 | Angular-Z velocity demand |
| yaw | float32 | Yaw demand |
| data | uint8 | Discrete state (IDLE / KILL / UNKILL) |

## Fields (ASV — [[core_msgs_asv]])

| Field | Type | Description |
|-------|------|-------------|
| data | uint8 | Discrete state (IDLE / KILL / UNKILL) |

## Usage

- See [[Topic Registry]] for topics that carry this message
- See [[JoystickController]] for the node that publishes it