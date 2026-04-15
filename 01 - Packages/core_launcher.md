---
tags:
  - package
  - ros2
type: package
---

# core_launcher

> **Top-level launch orchestrator that includes all other package launches.**  
> A thin `ros2launch` package — no Python runtime code, only an `__init__.py` and the master launch file. The launch file uses `IncludeLaunchDescription` to compose the full system from each sub-package's own launch file, ensuring every node starts with the correct namespace and remappings.

---

## Key Modules

### `core_launcher.__init__`

Empty — the package is launch-only with no importable Python API.

---

### `core_launcher.launch.launcher` — launcher.py

The single launch file. Structure:

```python
# Pseudocode outline
LaunchDescription([
    IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(core_dir, 'launch', 'param.launch.py')
        )
    ),
    IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(core_control_dir, 'launch', 'control.launch.py')
        )
    ),
    IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(core_behavior_tree_dir, 'launch', 'behavior_tree.launch.py')
        )
    ),
    IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(core_perception_dir, 'launch', 'perception.launch.py')
        )
    ),
    IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(core_gcs_dir, 'launch', 'gcs.launch.py')
        )
    ),
])
```

Each `IncludeLaunchDescription` may pass `launch_arguments` for variant selection (ROV vs. ASV, simulation vs. real hardware).

---

## Entry Points

None — launched via:

```bash
ros2 launch core_launcher launcher.py
```

---

## ROS 2 Topics

The launcher itself does not publish or subscribe. It orchestrates the nodes that do — see each sub-package's note for their topic lists.

---

## Dependencies

| Dependency | Purpose |
|---|---|
| `ros2launch` | Provides `IncludeLaunchDescription`, `PythonLaunchDescriptionSource` |

---

## Related Notes

- [[core]] — `param.launch.py` starts the [[ParameterBlackboard]]
- [[core_control]] — `control.launch.py` starts [[MovementController]], [[PixhawkController]], etc.
- [[core_behavior_tree]] — `behavior_tree.launch.py` starts [[BehaviorTreeNode]]
- [[core_perception]] — `perception.launch.py` starts [[CameraController]]
- [[core_gcs]] — `gcs.launch.py` starts [[Gcs]]
