---
tags:
  - class
  - ESPController
  - core_control
  - ROS2-node
  - ESP32
  - serial
  - battery
  - kill-switch
type: class
---

# ESPController

> [!info] Package & Location
> **Package:** `core_control.core_control`
> **File:** `core_control/core_control/esp_controller.py`

## Purpose

Serial interface to the ESP32 microcontroller. Parses sensor telemetry (battery voltages, kill switch, multiplexer state, depth, heading, echo sounder) and publishes it as ROS2 topics. Acts as a lower-level alternative/supplement to the Pixhawk for critical vehicle state.

## Constants

| Constant            | Value          | Description                             |
| --------------------| -------------- | --------------------------------------- |
| `ADS_MAX_VAL`       | 26096          | ADC full-scale value (ESP32 ADS1115)    |
| `GAIN_RATIO`        | 1069/1000      | Voltage divider gain ratio              |
| `OPEN_DRAIN_RATIO`  | 122/22         | Open-drain pull-up ratio                |
| `BAT_MAX`           | 16.8V          | Maximum safe battery voltage (4S LiPo)  |
| `BAT_MIN`           | 14.4V          | Minimum safe battery voltage (4S LiPo)  |

## Published Topics

| Topic          | Message Type | Description                       |
| -------------- | ------------- | --------------------------------- |
| `kill_switch`  | `Bool`        | Kill switch engaged state          |
| `jetson_batt`  | `Float64`     | Jetson battery voltage             |
| `motor_batt`   | `Float64`     | Motor battery voltage              |
| `mux_state`    | `String`       | Multiplexer state (auto/manual)    |

## Parsed Sensor Fields

The ESP32 sends structured serial data. The following fields are parsed and logged:

| Field               | Type    | Description                                |
| --------------------| ------- | ------------------------------------------ |
| `jetson_batt`       | float   | Jetson battery voltage (V)                 |
| `motor_batt`        | float   | Motor battery voltage (V)                  |
| `depth`             | float   | Depth reading (m)                           |
| `ks_state`          | int     | Kill switch state (0 or 1)                 |
| `dht22_raw`         | float   | Raw DHT22 temperature/humidity reading      |
| `tbs_pwm_in`        | int     | TBS Crossfire PWM input value               |
| `mux_state`         | string  | Multiplexer state (auto/manual)             |
| `heading_deg`       | float   | Compass heading in degrees                  |
| `echosounder_dist`  | float   | Echo sounder distance (m)                   |
| `echosounder_conf`  | float   | Echo sounder confidence (0–1)               |

## Serial Protocol

The ESP32 sends newline-terminated bulk sensor messages, typically in a key=value format. The controller parses each line and publishes the corresponding ROS2 topic.

## Voltage Calculation

Battery voltage is converted from raw ADC values:

```
voltage = raw_adc * (GAIN_RATIO) * (OPEN_DRAIN_RATIO) * (reference_voltage / ADS_MAX_VAL)
```

## Related Notes

- [[PixhawkController]] — Alternative/primary heading and mode source
- [[MovementController]] — Consumes `kill_switch` and `mux_state`
- [[Motor]] — Kill switch PWM constants relate to ESP kill switch state
- [[Gcs]] — Displays battery and kill switch state