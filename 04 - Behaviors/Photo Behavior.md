---
tags:
  - behavior
  - behavior-tree
type: behavior
---

# Photo Behavior

**Package**: [[core_behavior_tree]]
**File**: `behaviors/photo.py`

## Overview

Captures and publishes images of detected boxes (green/blue). Uses the current [[Mission Sequence|mission type]] to determine which box to photograph. Publishes encoded images for display and scoring. Paired as Photo_Fallback + Photo_Execution.

## Inheritance

```
Photo_Execution → BaseExecution → BaseBehavior → py_trees.behaviour.Behaviour
Photo_Fallback → BaseFallback → BaseBehavior → py_trees.behaviour.Behaviour
```

## Behavior Pair

### Photo_Fallback

| Status | Condition |
|--------|-----------|
| SUCCESS | No box target detected — photo already taken or not needed |
| RUNNING | Evaluating |
| FAILURE | Box target detected — need to capture photo |

### Photo_Execution

| Status | Condition |
|--------|-----------|
| SUCCESS | `time_threshold` elapsed with target detected — photo captured |
| RUNNING | Approaching box to capture image |
| FAILURE | Target lost before threshold |

## Topics

| Direction | Topic | Type | Description |
|-----------|-------|------|-------------|
| Subscribed | [[Topic Registry#detected\|detected]] | `Bool` | Whether box is detected |
| Subscribed | [[Topic Registry#dsc\|dsc]] | `Float64` | Steering command |
| Subscribed | [[Topic Registry#mission_type\|mission_type]] | `String` | GREEN_BOX or BLUE_BOX |
| Subscribed | [[Topic Registry#green_box_encoded\|green_box_encoded]] | `String` | Encoded green box image |
| Subscribed | [[Topic Registry#blue_box_encoded\|blue_box_encoded]] | `String` | Encoded blue box image |
| Published | [[Topic Registry#image_green_box\|image_green_box]] | `String` | Green box image for GCS |
| Published | [[Topic Registry#image_blue_box\|image_blue_box]] | `String` | Blue box image for GCS |
| Published | [[Topic Registry#yaw_effort\|yaw_effort]] | `Float64` | Yaw effort |
| Published | [[Topic Registry#speed_effort\|speed_effort]] | `Float64` | Forward speed |

## Key Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `time_threshold` | `float` | `2.0` | Seconds before capturing photo |
| `start_time` | `float` | `None` | Timestamp when detection started |

## Notes

- Selects green or blue box based on `mission_type` from [[Topic Registry#mission_type]]
- Encoded images are published to GCS display topics

## Cross-References

- [[Box Behavior]]
- [[BaseExecution]]
- [[BaseFallback]]
- [[Behavior Tree]]
- [[Mission Sequence]]
