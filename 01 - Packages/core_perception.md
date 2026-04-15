---
tags:
  - package
  - ros2
type: package
---

# core_perception

> **Camera capture, YOLO object detection, and DSC (Detection-Steering-Controller) steering.**  
> Runs the perception pipeline: grabs frames from a USB webcam, runs Ultralytics YOLO inference, computes a Desired Steering Course (DSC) from detection offsets, and publishes both the detection array and steering commands over ROS 2.

---

## Key Modules

### `core_perception.camera_controller` — CameraController

| Class | Description |
|---|---|
| `CameraController` | Primary perception ROS 2 node. Manages the full pipeline on each frame: **1)** capture from OpenCV `VideoCapture` (device index from `get_webcam_device_idx`), **2)** run inference via [[ObjectDetector]], **3)** compute DSC heading offset from detection bounding-box centre vs. image centre, **4)** publish `Detection` array and `ObjectCount`, **5)** publish `Controller` yaw correction when a target is locked. Uses [[FrameCounter]] to throttle inference rate and log FPS. |

**Pipeline Detail:**

```
USB Camera (V4L2)
      │
      ▼
  cv2.VideoCapture
      │
      ▼
  ObjectDetector.inference(frame)
      │
      ├─→ Detection[]  ──►  Publish Detection msg
      │                  ──►  Publish ObjectCount msg
      │
      ▼
  DSC Computation (bbox centre → heading offset)
      │
      ▼
  Publish Controller msg (yaw correction)
```

**DSC Steering Logic:**

The DSC (Detection-Steering-Controller) calculates the heading offset needed to centre the highest-confidence target in the camera frame:

1. Compute pixel offset: `delta_px = detection.centre_x - image.centre_x`
2. Convert to angular offset: `delta_deg = delta_px × (FOV_horizontal / image_width)`
3. Publish as `Controller` message with `angular_z = delta_deg × kp_dsc`

The proportional gain `kp_dsc` is loaded from the [[ParameterBlackboard]].

---

### `core_perception.temp` — CameraController (legacy)

| Class | Description |
|---|---|
| `CameraController` | Older variant of the camera controller kept for reference. Lacks DSC steering and the frame counter integration. May be used for debugging or side-by-side comparison. |

---

## Entry Points

| Name | Callable | Description |
|---|---|---|
| `camera_controller` | `core_perception.camera_controller:main` | Launch the full perception pipeline node. |

---

## ROS 2 Topics

### Published

| Topic | Message Type | Purpose |
|---|---|---|
| `Detection` | `Detection` | YOLO detection results (class, confidence, bbox). |
| `ObjectCount` | `ObjectCount` | Number of detections in the current frame. |
| `Controller` | `Controller` | DSC yaw correction command (only when target locked). |

### Subscribed

| Topic | Message Type | Purpose |
|---|---|---|
| `Camera` | `Camera` | Camera selection command — switches active video source. |
| `AutoControl` | `AutoControl` | Toggles whether DSC steering commands are published. |

---

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `model_path` | `string` | — | Path to the Ultralytics `.pt` weights file. |
| `confidence_threshold` | `double` | `0.5` | Minimum YOLO confidence to include a detection. |
| `inference_rate_hz` | `double` | `10.0` | Target inference frequency (frames/sec). |
| `kp_dsc` | `double` | `0.02` | Proportional gain for DSC heading correction. |
| `camera_vendor_id` | `string` | — | USB VID for auto-detecting the webcam. |
| `camera_product_id` | `string` | — | USB PID for auto-detecting the webcam. |

---

## Dependencies

| Dependency | Purpose |
|---|---|
| `rclpy` | Python ROS 2 client library |
| `core` | [[ObjectDetector]], [[FrameCounter]], [[Camera]], [[Topic]], [[Param]], `get_webcam_device_idx` |
| `core_msgs` | `Detection`, `ObjectCount`, `Controller`, `Camera`, `AutoControl` |
| `ultralytics` | YOLO model loading and inference |
| `opencv-python` | Camera capture (`cv2.VideoCapture`), image manipulation |
| `pyudev` | USB device enumeration for webcam auto-detection |

---

## Related Notes

- [[core]] — provides [[ObjectDetector]], [[FrameCounter]], [[Camera]], `get_webcam_device_idx`
- [[core_msgs]] — `Detection`, `ObjectCount`, `Controller` message definitions
- [[core_behavior_tree]] — `Finding` / `Unfinding` behaviors consume `Detection` messages; tree may override DSC `Controller` output
- [[core_control]] — [[MovementController]] merges DSC `Controller` output with behavior tree commands via MUX
- [[core_gcs]] — `Detection` messages forwarded to browser for visualisation
