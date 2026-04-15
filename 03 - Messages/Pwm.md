---
tags:
  - message
  - ros2-msg
type: message
---

# Pwm

> 12-channel PWM signal vector sent to thrusters / actuators.

## Package

- [[core_msgs]]
- [[core_msgs_asv]]

> **ROV vs ASV:** Identical in both packages.

## Constants

| Name | Value |
|------|-------|
| IDLE | 1500 |

## Fields

| Field | Type | Description |
|-------|------|-------------|
| channels | uint16[12] | PWM values for 12 output channels (IDLE = 1500) |

## Usage

- Published by [[MotorController]]
- Subscribed by [[PWMController]], [[GCS]]
- See [[Topic Registry]] for the exact topic names