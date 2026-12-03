# Architecture — Acting System

> Proposal-only design. Nothing in this document is merged or implemented.

---

## 1. Engine Separation

The acting pipeline is split into three logical engines with **proposal-only** boundaries:

| Engine | Responsibility |
|---|---|
| **Body Engine** | Root-level pose, root motion, body IK targets |
| **Face Engine** | Blendshape / expression interpolation, eye tracking, lip sync |
| **Pose Mixer** | Per-bone priority arbitration, weight blending, override queues |

### 1.1 Single-Writer Ownership

* **One writer per bone/property per frame.**  All other systems must read or request via the Pose Mixer arbitration layer.
* When multiple subsystems request the same bone in a single frame, the Pose Mixer resolves conflicts using a deterministic priority list.
* No component may directly write to a bone matrix outside its declared ownership domain.

### 1.2 Interruption-Safe Transitions

* Every acting clip must define `interruption_behavior` (fade, snap, queue).
* Transitions are **interruptible** — a higher-priority request may cancel or crossfade the current clip.
* State machines track active clip IDs so that unexpected early-ends do not leave bones in zero-rotation.

### 1.3 Godot 4.7.2 API Validation

* This project targets **Godot 4.7.2**.  Before any PR merge the acting system must pass the Godot 4.7.2 validation matrix:
  * `AnimationNodeStateMachinePlayback` API compatibility
  * `Skeleton3D` bone lookup stability
  * Custom `Viewport` render-target behavior for VR passthrough overlays
* Validation is recorded in CI logs and attached to the merge commit.

### 1.4 Separate Licensing Checks

| Category | License check target |
|---|---|
| **Plugins** | All dependency and plugin license compatibility (GPLv3, MIT, Apache 2.0, custom) |
| **Sample Avatars** | Asset-level license verification (CC-BY-4.0, CC0, proprietary) |

Plugins and sample avatars are checked independently — a plugin may be MIT-licensed while a sample avatar uses CC-BY-4.0.  No cross-contamination of licenses is allowed.

---

*This file is a proposal document.  Changes do not affect the runtime or the main branch.*
