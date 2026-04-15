---
tags:
  - class
  - ObjectDetector
  - core/perception
  - YOLO
  - inference
type: class
---

# ObjectDetector

> [!info] Package & Location
> **Package:** `core.core.perception`
> **File:** `core/core/perception/image/inference.py`

## Purpose

YOLO-based object detector for buoys, boxes, and docking targets. Runs inference on camera frames using TensorRT-accelerated YOLO models and provides detection state to the behavior tree and docking subsystem.

## Constructor

```python
__init__(self, model_path, node, class_names, width=1280, height=960, fps=30)
```

| Parameter    | Type     | Description                                      |
| ------------ | -------- | ------------------------------------------------- |
| `model_path` | `str`    | Path to the TensorRT `.engine` model file        |
| `node`       | `Node`   | ROS2 node reference for logging/publishing        |
| `class_names`| `list`   | List of class names the model can detect          |
| `width`      | `int`    | Input image width (default 1280)                  |
| `height`     | `int`    | Input image height (default 960)                  |
| `fps`        | `int`    | Target frames per second (default 30)             |

## Key Attributes

| Attribute                | Type   | Default | Description                                       |
| ------------------------ | ------ | ------- | ------------------------------------------------- |
| `conf_threshold_buoy`    | float  | 0.15    | Confidence threshold for buoy detections           |
| `conf_threshold_box`     | float  | 0.4     | Confidence threshold for box detections            |
| `pid_adjust`             | int    | 200     | PID adjustment value for docking steering          |
| `treshold`               | float  | 0.25    | General detection threshold (note: typo in source) |

## Public Methods

### `process_frame(mission, arena, img, cap, node) -> (img, yaw_state, detected)`

Main inference pipeline. Runs YOLO on the provided frame, filters detections by `arena` and `mission` context, and returns:
- **`img`**: Annotated frame with bounding boxes drawn
- **`yaw_state`**: Steering correction value for docking/PID
- **`detected`**: Boolean indicating whether a target was found

### `buoy_detected() -> bool`

Returns `True` if a buoy was detected in the most recent frame.

### `dock_detected() -> bool`

Returns `True` if a docking target was detected in the most recent frame.

### `green_box_detected() -> bool`

Returns `True` if a green box was detected in the most recent frame.

### `blue_box_detected() -> bool`

Returns `True` if a blue box was detected in the most recent frame.

### `draw_detections()`

Draws bounding boxes and labels on the current frame for visualization.

### `run()`

Main execution loop — captures frames from the camera, processes them, and publishes detection state.

## Published Topics

| Topic   | Message Type | Description                     |
| ------- | ------------ | ------------------------------- |
| `dsc`   | `Float64`    | Docking steering correction value|

## Subscribed Topics

| Topic   | Message Type | Description                              |
| ------- | ------------ | ---------------------------------------- |
| `arena` | `String`     | Current arena identifier (filtering context)|

## Related Notes

- [[CameraController]] — Composes two `ObjectDetector` instances
- [[DockingController]] — Consumes `dsc` for GPS-based docking
- [[PIDController]] — Consumes yaw effort derived from detections
- [[MotorController]] — Converts detection-driven efforts to PWM