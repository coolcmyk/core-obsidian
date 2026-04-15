---
tags:
  - motor
  - hardware
  - pwm
type: utility
---

# PWM Motor Model

**Package**: [[core_behavior_tree]]
**File**: `motor_controller/motor.py`

## Overview

The `Motor` class converts normalized effort values (-1.0 to 1.0) into raw PWM signals for the Sabertooth motor controllers. PWM values are sent to the PWM controller board which drives the thrusters.

## Key Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `STANDBY` | `1500` | Neutral PWM — motor stopped |
| `MIN_PWM` | `1100` | Full reverse |
| `MAX_PWM` | `1900` | Full forward |
| `DEADZONE` | (config) | Effort below this is treated as zero |

## Channel Mapping

| Channel | Constant | Hardware |
|---------|----------|----------|
| `Channel.MOTOR_X` | `0` | Forward/aft thruster (surge) |
| `Channel.MOTOR_Y` | `2` | Lateral/yaw thruster (yaw) |

## Conversion: `Motor.autonomous()`

```
effort (-1.0 .. 1.0) → PWM (1100 .. 1900)
```

| Effort | PWM | Action |
|--------|-----|--------|
| `-1.0` | `1100` | Full reverse |
| `0.0` | `1500` | Stopped (STANDBY) |
| `+1.0` | `1900` | Full forward |

### Formula

```python
pwm = STANDBY + (effort * (MAX_PWM - STANDBY))
# or equivalently:
pwm = 1500 + (effort * 400)
```

| effort | calculation | PWM |
|--------|------------|-----|
| -1.0 | 1500 + (-1.0 × 400) | 1100 |
| -0.5 | 1500 + (-0.5 × 400) | 1300 |
| 0.0 | 1500 + (0.0 × 400) | 1500 |
| +0.5 | 1500 + (0.5 × 400) | 1700 |
| +1.0 | 1500 + (1.0 × 400) | 1900 |

## Effort Flow

```
Behavior → [[Topic Registry#yaw_effort|yaw_effort]] / [[Topic Registry#speed_effort|speed_effort]]
    → MotorController
        → Motor.autonomous(effort)
            → PWM value
                → [[Topic Registry#pwm|pwm]] topic
                    → PWMController (hardware)
```

## Notes

- Efforts within the deadzone are clamped to 0.0 (STANDBY)
- The PWM range 1100–1900 gives 400µs of range on each side of STANDBY
- Sabertooth controllers interpret 1500µs as stopped

## Cross-References

- [[Movement Controller (BT)]]
- [[Topic Registry]]
- [[Behavior Tree]]
