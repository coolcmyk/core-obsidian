---
tags:
  - class
  - TopicFactory
  - core/utils
  - ROS2
  - QoS
type: class
---

# TopicFactory

> [!info] Package & Location
> **Package:** `core.core.utils`
> **File:** `core/core/utils/factory.py`, `core/core/utils/config.py`

## Purpose

Factory class for creating ROS2 publishers and subscribers with consistent QoS profiles. Centralizes topic configuration and automatically applies TRANSIENT_LOCAL durability for topics listed in the `target` set, ensuring late-joining subscribers receive the last published message.

## Constructor

```python
__init__(self, topic_name, msg_type, latch=False)
```

| Parameter    | Type     | Default | Description                                    |
| ------------ | -------- | ------- | ---------------------------------------------- |
| `topic_name` | `str`    | —       | ROS2 topic name (e.g., `"pwm"`, `"arena"`)    |
| `msg_type`   | `type`   | —       | ROS2 message class (e.g., `Pwm`, `String`)   |
| `latch`      | `bool`   | `False` | If `True`, uses TRANSIENT_LOCAL durability     |

## Public Methods

### `createPublisher(node) -> Publisher`

Creates a ROS2 publisher on `node` with the configured QoS profile.

- If `self.topic_name` is in `self.target` **or** `latch=True`, the publisher uses **TRANSIENT_LOCAL** durability and a **reliable** reliability policy.
- Otherwise, uses **VOLATILE** durability with **best_effort** reliability.

| Parameter | Type    | Description               |
| --------- | ------- | ------------------------- |
| `node`    | `Node`  | ROS2 node to create on    |
| **Returns** | `Publisher` | Configured ROS2 publisher |

### `createSubscriber(node, callback) -> Subscriber`

Creates a ROS2 subscriber on `node` with the configured QoS profile matching the publisher's QoS.

| Parameter  | Type       | Description                         |
| ---------- | ---------- | ----------------------------------- |
| `node`     | `Node`     | ROS2 node to create on              |
| `callback` | `Callable` | Message callback function           |
| **Returns** | `Subscriber` | Configured ROS2 subscriber         |

## QoS Profile Logic

```python
if topic_name in target or latch:
    QoSProfile(
        depth=10,
        durability=TRANSIENT_LOCAL,
        reliability=RELIABLE
    )
else:
    QoSProfile(
        depth=10,
        durability=VOLATILE,
        reliability=BEST_EFFORT
    )
```

## Target Set (`config.py`)

The `target` set in `config.py` lists topic names that should always use TRANSIENT_LOCAL durability. Typically includes configuration topics like `arena`, `mission_type`, `st_speed`, etc.

## Related Notes

- [[ParameterBlackboard]] — Publishes latched configuration topics via TopicFactory
- [[MovementController]] — Creates all its topics via TopicFactory
- [[CameraController]] — Uses TopicFactory for image detection topics