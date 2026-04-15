---
tags:
  - mission
  - behavior-tree
type: utility
---

# Mission Sequence

**Package**: [[core_behavior_tree]]

## Overview

The KKI-25 ASV executes a fixed sequence of mission phases, each implemented as a Fallback + Execution behavior pair. The current mission index is tracked via the [[Topic Registry#mission]] topic and advances on `SUCCESS`.

## Default Mission Sequence

```
Mission 0: Reverse       → Flip arena A↔B
Mission 1: Buoy          → Approach buoy pair
Mission 2: Finding       → Search for target (forward sweep)
Mission 3: Photo         → Capture box images
Mission 4: Unfinding     → Search (reverse sweep)
Mission 5: Box           → Cycle mission type (BUOY→GREEN_BOX→BLUE_BOX→DOCKING)
```

## MISSIONS_CONFIG

The sequence is defined in `MISSIONS_CONFIG`, a dictionary mapping mission indices to behavior constructor pairs:

```python
MISSIONS_CONFIG = {
    0: (Reverse_Fallback, Reverse_Execution),
    1: (Buoy_Fallback, Buoy_Execution),
    2: (Finding_Fallback, Finding_Execution),
    3: (Photo_Fallback, Photo_Execution),
    4: (Unfinding_Fallback, Unfinding_Execution),
    5: (Box_Fallback, Box_Execution),
}
```

## How It Works

1. **Mission index** starts at 0 and is published to [[Topic Registry#mission]]
2. The [[Behavior Tree]] `Selector` node checks the current mission's **Fallback** behavior
3. If Fallback returns `FAILURE`, the **Execution** behavior runs
4. When Execution returns `SUCCESS`, the mission index increments
5. The next mission's Fallback + Execution pair is evaluated on the next tick
6. After all missions complete, the system enters [[Idle Behavior]] (mission == 100)

## Mission Type Cycling

[[Box Behavior]] additionally cycles the `mission_type` parameter:

```
BUOY → GREEN_BOX → BLUE_BOX → DOCKING
```

This allows the same [[Buoy Behavior]] and [[Photo Behavior]] to target different objects across multiple passes.

## Mission Flow Diagram

```
┌──────────┐
│ Reverse   │  Flip arena A↔B
│ (always   │
│  SUCCESS) │
└────┬─────┘
     │
┌────▼─────┐
│ Buoy     │  Approach buoy pair via DSC
│ (SUCCESS │
│  on lost)│
└────┬─────┘
     │
┌────▼─────┐
│ Finding  │  Forward sweep search
│ (SUCCESS │
│  found)  │
└────┬─────┘
     │
┌────▼─────┐
│ Photo    │  Capture box image
│ (SUCCESS │
│  timer)  │
└────┬─────┘
     │
┌────▼─────┐
│ Unfinding│  Reverse sweep search
│ (SUCCESS │
│  found)  │
└────┬─────┘
     │
┌────▼─────┐
│ Box      │  Cycle mission type
│ (always  │
│  SUCCESS)│
└──────────┘
```

## Cross-References

- [[Behavior Tree]]
- [[Reverse Behavior]]
- [[Buoy Behavior]]
- [[Finding Behavior]]
- [[Photo Behavior]]
- [[Unfinding Behavior]]
- [[Box Behavior]]
- [[Idle Behavior]]
- [[Topic Registry]]
