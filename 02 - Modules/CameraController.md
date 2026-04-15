---
tags:
  - class
  - CameraController
  - core_perception
  - ROS2-node
  - YOLO
  - camera
type: class
---

# CameraController

> [!info] Package & Location
> **Package:** `core_perception.core_perception`
> **File:** `core_perception/core_perception/camera_controller.py`

## Purpose

Dual-camera YOLO detection node running at 30 FPS. Composes two [[ObjectDetector]] instances (one for buoys, one for boxes) and publishes detection state and encoded images to ROS2 topics for the behavior tree and GCS.

## ROS2 Node

- **Node name:** `"front_camera"`
- **Loop rate:** 30 FPS

## Composed Components

| Component              | Model Path          | Class Names         | Description                      |
| ---------------------- | ------------------- | -------------------- | -------------------------------- |
| Buoy detector          | `buoy_v1.engine`   | buoy classes         | Detectors buoys and docking targets |
| Box detector           | `box_v1.engine`     | box classes          | Detects green and blue boxes     |

## Camera Serials

| Camera  | Serial / Device ID                          | Orientation |
| ------- | ------------------------------------------- | ----------- |
| Up      | `046d_C270_HD_WEBCAM_E0198440`             | Forward-facing |
| Down    | `Generic_HD_camera_20201212000000`          | Downward-facing |

## Published Topics

| Topic                | Message Type | Description                              |
| -------------------- | ------------ | ---------------------------------------- |
| `dsc`                | `Float64`    | Docking steering correction               |
| `detected`           | `Bool`       | Whether a target was detected             |
| `camera_processed`   | `Image`      | Annotated camera frame (processed)        |
| `green_box_encoded`  | `Image`      | Encoded image with green box bounding box|
| `blue_box_encoded`   | `Image`      | Encoded image with blue box bounding box |

## Subscribed Topics

| Topic          | Message Type | Description                              |
| -------------- | ------------ | ---------------------------------------- |
| `mission_type` | `String`     | Current mission (filters detection mode) |
| `arena`        | `String`     | Current arena (filters detection class) |
| `rc6`          | `Float64`    | RC channel 6 (selects camera mode)      |

## Detection Pipeline

```
Camera Frame ──► ObjectDetector.process_frame(mission, arena, img, cap)
                     │
                     ├── Buoy detector (if mission requires)
                     └── Box detector (if mission requires)
                     │
                     ├── dsc (docking steering correction)
                     ├── detected (bool)
                     ├── camera_processed (annotated image)
                     ├── green_box_encoded
                     └── blue_box_encoded
```

## Key Behavior

- Each detector instance runs independently on its assigned camera
- Detection is gated by `mission_type` and `arena` — only relevant classes are searched per mission
- The `dsc` output feeds directly into [[MotorController]] for docking approach
- Camera selection between up/down uses `rc6` channel

## Related Notes

- [[ObjectDetector]] — Core YOLO inference engine composed twice here
- [[MotorController]] — Consumes `dsc` output
- [[Gcs]] — Receives `camera_processed`, `green_box_encoded`, `blue_box_encoded`
- [[BehaviorTreeNode]] — Consumes `detected` topic
- [[MovementController]] — Consumes `dsc` for docking steering