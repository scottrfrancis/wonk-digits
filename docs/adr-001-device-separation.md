# ADR-001 — Device Separation of Concerns

**Status:** Proposed
**Supersedes:** Fleet assignment in `digit-project-plan.md` §1

---

## The principle

> **Separate by loop rate and failure domain — not by device type.**

The instinct to make the G2 a controller and the GPU box the brain is correct, but the reason matters more than the conclusion, because the reason tells you where the *other* boundaries go.

**The GPU box is going to be busy.** It trains policies, serves your resident LLM, and runs a VLM. A GPU training run causes CPU scheduling jitter. A soft-realtime 30Hz servo loop sharing a box with that is a loop that will randomly stutter, and you will spend a weekend blaming the servos.

**The G2's value isn't that it's a "hand controller." It's that it's quiet, dedicated, and uncontended.** That's worth more than its clock speed. Skylake at 3.2GHz doing nothing else beats a 7945 doing everything else.

---

## The one correction

**Do not split cameras from servos.**

LeRobot records `(observation, action)` pairs at 30Hz. If the wrist camera and the servo bus live on different machines, every frame carries clock skew and network jitter into your dataset. Timestamp drift is the quiet killer of imitation learning — recall the standing advice that most LeRobot failures are data/hardware alignment, not the model.

**LeKiwi already answers this:** the Pi holds *both* the cameras and the motor bus; the GPU box holds the policy. One clock owns everything that must share a timestamp.

But that rule only applies to the **visuomotor** cameras. **CAM-2 (screen) is a different latency class entirely** — 1–2 fps, semantic, and explicitly *not* part of the policy observation. It has no timestamp contract with the servo loop. So it can live anywhere.

**That's where the OrangePi goes.**

---

## The architecture

```mermaid
flowchart TB
    subgraph HOST["G2 #1 · digit_host · 30Hz · quiet box"]
        AB["Arm bus · USB serial · STS3215/3250"]
        HB["Hand bus · USB serial · SCS0009"]
        C1["CAM-1 wrist · MJPEG 640x480@30"]
        C3["CAM-3 overhead · MJPEG 640x480@30"]
    end

    subgraph SCREEN["OrangePi 5+ · screen_node · 1-2Hz"]
        C2["CAM-2 · 4K + polarizer"]
        RK["RKNN: PaddleOCR / YOLO<br/>on the 6-TOPS NPU"]
        C2 --> RK
    end

    subgraph BRAIN["GPU host · 7945 / RTX 4500 · contended, and that is fine"]
        POL["ACT policy · sync inference<br/>+ temporal ensembling"]
        REC["lerobot-record + NVENC encode"]
        AGT["Agent loop · 0.1Hz"]
        TRN["Training"]
    end

    HOST -->|"ZMQ :5555<br/>joint+hand states, frames, t"| POL
    POL -->|"joint targets, pose_index"| HOST
    HOST --> REC
    SCREEN -->|"ZMQ :5556<br/>screen_text, field_state, t"| AGT
    AGT -->|"task intent"| POL
    REC --> TRN
    TRN -->|"checkpoints"| POL
```

| Node | Owns | Rate | Why here |
|---|---|---|---|
| **G2 #1** — `digit_host` | Arm bus, hand bus, CAM-1, CAM-3 | 30Hz | One clock for everything the dataset must align. Uncontended. |
| **OrangePi 5+** — `screen_node` | CAM-2 + polarizer, RKNN OCR/detect | 1–2Hz | Different latency class. Offloads 4K USB off the G2's shared controller. Publishes *semantics*, not frames. |
| **GPU host** | Policy, recording, NVENC, training, agent, VLM | 30Hz infer / offline train | The GPU, and the LAN makes the hop free |
| **G2 #2** | Cold spare + staging | — | Identical hardware = swap in minutes |

---

## Why the OrangePi here is not the scope creep I warned about

I told you to put the OPi in a drawer until M9. This is the exception, and the distinction is sharp:

- ❌ **Scope creep:** porting the visuomotor policy to RKNN. Unbounded, replaces working x86, buys nothing in v1.
- ✅ **This:** a bounded node with a narrow interface — frames in, `{text, field_state, timestamp}` out. It *removes* a problem (4K on the G2's single shared USB 3.0 controller) instead of adding one.

And it improves the project plan: **M4 is your parallel track and your riskiest unknown.** Putting it on its own box means it shares *zero* dependencies with the arm — different machine, different repo, different failure domain. You can build the screen reader to completion while the SO-101 is still in a shipping container, and nothing you do to the G2 can break it.

It also happens to be familiar RKNN/RK3588 turf from prior embedded NPU computer-vision work, so the NPU-accelerated OCR is the cheapest thing in the project for this builder specifically.

**The line to hold:** the OPi runs *perception*, never *policy*. The moment you're tempted to move ACT onto it, that's M10 and the drawer reopens.

---

## The commitment that makes this work

**CAM-2 never enters the policy observation.**

The whole split rests on this. The screen camera feeds the *agent and verify* loops, not ACT. If you ever pipe CAM-2 into the visuomotor observation, it acquires a timestamp contract with the servo loop, and then it must move back onto the G2 and the clean separation collapses.

Say it out loud now, write it in the `DigitRobot` docstring, and don't relitigate it at 11pm in October.

**Corollary — clock sync:** NTP is sufficient here, and only because nothing cross-box shares a 30Hz timestamp. If that ever changes, you're in PTP territory. Which is one more reason it shouldn't change.

---

## Consequences

**Good:**
- Servo loop isolated from GPU jitter — the failure mode you'd never have diagnosed
- Skylake encoding bottleneck gone (NVENC on the GPU box)
- 4K USB contention gone (moved to the OPi)
- M4 becomes a fully independent track
- LAN latency → sync inference → ACT temporal ensembling stays available

**Costs:**
- Three boxes to keep on the same LeRobot version. Pin it. `0.5.x` at time of writing.
- ZMQ camera type has an open bug in the HIL path (issue #3330). You're *not* using ZMQ cameras — `digit_host` publishes robot state à la `lekiwi_host` — so this shouldn't bite you. Verify before you depend on it.
- OPi is ARM64: PaddleOCR/RKNN there, no LeRobot. Keep it that way.

**Open:**
- Is the GPU box physically near the bench? If yes, a 5m USB run is *possible* — but don't. The isolation argument holds regardless of cable length.
