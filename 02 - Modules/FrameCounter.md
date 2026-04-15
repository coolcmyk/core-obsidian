---
tags:
  - class
  - FrameCounter
  - core/mission
  - debounce
  - timer
type: class
---

# FrameCounter

> [!info] Package & Location
> **Package:** `core.core.mission`
> **File:** `core/core/mission/frame_counter.py`

## Purpose

Timer-based detection debounce mechanism. Prevents transient false-positive detections from triggering mission transitions. Requires a detection to persist for a configurable number of frames before it is considered valid.

## Constructor

```python
__init__(self, frame_amount)
```

| Parameter      | Type  | Description                                    |
| -------------- | ----- | ---------------------------------------------- |
| `frame_amount` | `int` | Number of consecutive frames required for confirmation |

## Public Methods

### `reset()`

Resets the internal counter to zero. Called when detection is lost or when a new detection sequence begins.

### `is_enough() -> bool`

Returns `True` if the counter has reached `frame_amount`, indicating the detection has persisted long enough to be considered valid.

### `is_started() -> bool`

Returns `True` if the counter is greater than zero (detection has begun incrementing), even if `is_enough()` is not yet `True`.

### `get() -> int`

Returns the current counter value.

## Typical Usage

```python
# In a behavior tree action node:
if detector.target_detected():
    counter.increment()  # Note: increment is implicit or explicit
    if counter.is_enough():
        # Detection confirmed — transition to next mission
        return py_trees.common.Status.SUCCESS
    else:
        return py_trees.common.Status.RUNNING
else:
    counter.reset()
    return py_trees.common.Status.FAILURE
```

## Why Not Just a Single Frame?

Single-frame detection is unreliable due to:
- YOLO model false positives on noise/ glare
- Transient occlusion (waves)
- Camera artifacts

The `FrameCounter` ensures robustness by requiring `N` consecutive frames of detection, acting as a temporal low-pass filter.

## Related Notes

- [[BehaviorTreeNode]] — BT nodes use FrameCounter for mission transitions
- [[MissionTreeBuilder]] — Creates condition/action nodes that use FrameCounter
- [[ObjectDetector]] — Detection source that triggers FrameCounter
- [[CameraController]] — Runs detector at 30 FPS