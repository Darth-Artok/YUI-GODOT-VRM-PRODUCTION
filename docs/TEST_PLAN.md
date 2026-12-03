# Test Plan — Acting System Integration

> Every test below is marked **NOT RUN** until a human verifies it with real assets and an actual engine build.

---

## Test Status Legend

| Field | Requirement |
|---|---|
| **Verdict** | `NOT RUN` (mandatory) |
| **Evidence** | Attach at minimum: commit SHA, engine build tag, model SHA-256, hardware/device, CI logs, and/or video proof |

Every test case below must list the evidence fields before a `NOT RUN` verdict can be lifted.

---

## Acting Tests

| ID | Description |
|---|---|
| **ACT-01** | Asymmetric idle — verify left/right limbs drift independently without causing root oscillation. |
| **ACT-02** | Breathing — smooth chest expansion/contraction at 0.2 Hz with no bone snapping. |
| **ACT-03** | Transition continuity — verify no pose jump when crossfading between two full-body clips. |

## IK Tests

| ID | Description |
|---|---|
| **IK-01** | Arm IK — left and right hand targets move smoothly through the workspace without singularities. |
| **IK-02** | Leg IK — foot targets maintain ground contact during simulated step cycle. |

## Joint Tests

| ID | Description |
|---|---|
| **JOINT-01** | Joint continuity — verify no discontinuous jumps when blending through a multi-joint chain (spine → neck → head). |

## Balance Tests

| ID | Description |
|---|---|
| **BAL-01** | Balance recovery — after an external push impulse, the character returns to idle within 2 s. |

## Integration Tests

| ID | Description |
|---|---|
| **INT-01** | Model integrity — full VRM model loads, all bones resolve, blendshapes clamp to [0, 1], and export round-trips without corruption. |

---

## Evidence Template (one per test)

```
commit_sha  :
engine_build:
model_hash  :
device      :
logs        :
video       :
verdict     : NOT RUN
```

---

*This test plan is a living document.  New test IDs must follow the naming convention above.*
