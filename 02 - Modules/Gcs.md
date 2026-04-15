---
tags:
  - class
  - Gcs
  - core_gcs
  - WebSocket
  - ROS2
  - ground-control
type: class
---

# Gcs

> [!info] Package & Location
> **Package:** `core_gcs.core_gcs`
> **File:** `core_gcs/core_gcs/gcs.py`

## Purpose

WebSocket-based Ground Control Station (GCS) server. Aggregates telemetry from ROS2 topics and streams JSON data to connected web clients in real-time, enabling remote monitoring of vessel state, camera feeds, and mission progress.

## Subscribed Topics

| Topic              | Message Type | Description                              |
| ------------------ | ------------ | ---------------------------------------- |
| `pwm`              | `Pwm`        | Current PWM values (motor state)         |
| `arena`            | `String`     | Current arena identifier                 |
| `camera_processed` | `Image`      | Annotated camera frame                   |
| `image_green_box`  | `Image`      | Green box detection frame               |
| `image_blue_box`   | `Image`      | Blue box detection frame                |
| `pixhawk`          | `Pixhawk`    | Full Pixhawk telemetry                  |
| `mission`          | `String`     | Current mission name                    |
| `pxmode`           | `String`     | Pixhawk flight mode                     |

## WebSocket Server

- **Host:** `0.0.0.0` (all interfaces)
- **Port:** `8000`
- **Protocol:** WebSocket (JSON frames)

## Broadcast JSON Schema

Each broadcast frame contains:

```json
{
  "lon": "<longitude>",
  "lat": "<latitude>",
  "alt": "<altitude>",
  "msg_spd": "<speed>",
  "msg_heading": "<heading_degrees>",
  "track": "<GPS_track>",
  "speed": "<GPS_speed>",
  "yaw": "<yaw_effort>",
  "comm": "<mission_status>"
}
```

| Field         | Source        | Description                          |
| ------------- | ------------- | ------------------------------------ |
| `lon`         | Pixhawk GPS   | Longitude                            |
| `lat`         | Pixhawk GPS   | Latitude                             |
| `alt`         | Pixhawk GPS   | Altitude (m)                         |
| `msg_spd`     | Pixhawk GPS   | Speed (m/s)                          |
| `msg_heading` | Pixhawk IMU   | Heading in degrees                   |
| `track`       | Pixhawk GPS   | GPS track angle                      |
| `speed`       | Pixhawk GPS   | Ground speed (m/s)                   |
| `yaw`         | Movement      | Current yaw effort                   |
| `comm`        | Mission       | Mission status string                |

## Architecture

```
ROS2 Topics ──► Gcs Node ──► WebSocket Server (:8000)
                                     │
                                     ├── Browser Client 1
                                     ├── Browser Client 2
                                     └── ...
```

## Key Behavior

- Images (`camera_processed`, `green_box`, `blue_box`) are base64-encoded before transmission
- Handles multiple simultaneous WebSocket clients
- Non-blocking: topic subscriptions run in the ROS2 executor while WebSocket runs in its own async loop

## Related Notes

- [[PixhawkController]] — Primary source of GPS and heading data
- [[CameraController]] — Source of camera imagery
- [[MovementController]] — Source of yaw/speed telemetry
- [[ESPController]] — Alternative battery/kill switch data source