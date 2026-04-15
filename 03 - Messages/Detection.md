---
tags:
  - message
  - ros2-msg
type: message
---

# Detection

> Reports which competition objects / obstacles the vision system has detected.

## Package

- [[core_msgs]]
- [[core_msgs_asv]]

> **ROV vs ASV:** Identical in both packages.

## Constants

| Name | Value |
|------|-------|
| DETECTED | True |
| NOT_DETECTED | False |

## Fields

| Field | Type | Description |
|-------|------|-------------|
| orange_flare | bool | Orange flare detected |
| red_green_gate | bool | Red-green gate detected |
| red_gate | bool | Red gate detected |
| green_gate | bool | Green gate detected |
| flare_count | uint8 | Number of flares seen |
| red_flare | bool | Red flare detected |
| yellow_flare | bool | Yellow flare detected |
| blue_flare | bool | Blue flare detected |
| bucket_count | uint8 | Number of buckets seen |
| red_bucket_count | uint8 | Number of red buckets seen |
| blue_bucket_count | uint8 | Number of blue buckets seen |

## Usage

- See [[Topic Registry]] for topics that carry this message
- See vision / detection nodes for publishers