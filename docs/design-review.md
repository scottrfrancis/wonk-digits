# Design Review — Project Digit

**Reviewer question:** *Solid architecture concept? Milestones that start from what I can do? Did we consider ROS? Simulation approach? Concrete screen-camera plan while the hand ships?*

---

## 0. Scorecard

| Question | Verdict |
|---|---|
| Solid architecture concept? | ⚠️ **Partial.** Device layout is decided (ADR-001). **No layer concept.** → §1 |
| Milestones start from what you can do? | ⚠️ **Partial.** Parallel track is right; "what can I do with zero hardware" was never answered. → §5 |
| ROS / OS substrates considered? | ❌ **Gap. Never considered it.** → §2 |
| Simulation approach? | ❌ **Gap.** Mentioned for the dexterous-hand data problem, then dropped when pose quantization made it "unnecessary." That was convenient reasoning. → §3 |
| Clear screen-camera plan? | ❌ **Not concrete enough.** → §4 |

Two real gaps, three partials. §2 and §3 are the ones that would have bitten you.

---

## 1. The architecture concept (the missing layer stack)

ADR-001 says *where things run*. It never said *what the things are*. Here's the concept:

```mermaid
flowchart TB
    L5["L5 · TASK<br/>agent: what to type and why"]
    L4["L4 · VERIFICATION<br/>screen read → did it work? → retry"]
    L3["L3 · CONTROL<br/>scripted ⇄ ACT ⇄ VLA · THE SWAP POINT"]
    L2["L2 · REGISTRATION<br/>frame graph: camera↔workspace↔arm↔keygrid"]
    L1["L1 · MOTION<br/>IK, move_to(), poke(), set_pose()"]
    L0["L0 · ACTUATION<br/>arm bus + hand bus"]
    L5 --> L4 --> L3 --> L2 --> L1 --> L0
```

**The load-bearing claim: every layer has a standalone deliverable.**

| Stack | You get | Milestone |
|---|---|---|
| L0+L1 | It moves | M1–M3 |
| +L2 | It touches a **named key** | M5–M6 |
| +L3 scripted | It **types** | M7 |
| +L3 ACT | It **learns** to type | M8 |
| +L4 | It types **reliably** | M7/M9 |
| +L5 | It does **tasks** | M9 |

**L3 is the swap point and the whole reason for the design.** Scripted, ACT, and a VLA all satisfy the same interface: observation in, `(joint_targets, pose_index)` out. You can swap them without touching anything above or below. That's what makes "start scripted, learn later" honest rather than a promise you'd have to rewrite to keep.

**L2 is the layer I under-specified, and it's where the project actually lives.** See §2 — it's the reason ROS is even a question.

---

## 2. ROS — the gap, and the answer

### Verdict: **no ROS for v1. Steal tf2's idea, not ROS.**

**Why not ROS 2:**
- LeRobot is the substrate you're here to learn, and it is deliberately *not* ROS. Its paper describes it as its own shared middleware for teleoperation and policy control. Running both means learning two systems and debugging their seam.
- **You don't need what ROS is good at.** MoveIt2's collision-aware planning solves obstacle fields; your workspace is a flat keyboard. `ros2_control`'s realtime executors solve hard-RT; you need soft. Nav2 is irrelevant. You'd pay the whole tax for one feature.
- Your three-node ZMQ split is ~200 lines. ROS 2 is a distribution.

**What ROS has that you *will* miss: `tf2`.**

This project is drowning in coordinate frames — camera → workspace → arm base → wrist → fingertip, plus screen pixels → screen plane → key grid. Every one is timestamped and every one drifts. That is precisely and exactly what tf2 exists for, and rolling your own chain of homographies is how you end up with a sign error you find in November.

**The move: `pytransform3d`'s `TransformManager`.** It's tf2's frame graph — named frames, composed transforms, query any-to-any — in pure Python with no ROS. That's your L2. Take the idea, skip the distribution.

### The escape hatch is real, so this isn't a one-way door

If you ever need MoveIt2 or `ros2_control`, bridges already exist and are maintained:

- **`lerobot-ros`** (ycheng517) — connects any `ros2_control`- or MoveIt2-compatible arm to LeRobot's full stack, including teleop dataset collection and IL/RL training. Tested on **Jazzy, Python 3.12** — the same Python as your Ubuntu 24.04 boxes, so the venv lines up. It even ships a **simulated SO-101 keyboard-teleop demo**.
- **`rosetta`** — ROS 2 ⇄ LeRobot bridge: records episodes to `rosbag2` with task prompts in bag metadata, plus `bag_to_lerobot.py` to convert.

So: LeRobot-native now, ROS later if an OT integration ever demands it. Choosing simple today costs you nothing tomorrow.

**One thing to note for the drawer:** if this ever ships into a real OT environment, ROS 2 (Jazzy/Kilted, Zenoh RMW) is the language that ecosystem speaks. That's an M10 concern, not an M1 one.

---

## 3. Simulation — the gap I talked myself out of

I dropped sim because pose quantization killed the *data* argument. But data was never the only argument, and **you're blocked on shipping right now** — which is exactly when sim pays.

### Both models already exist

- **SO-101**: MuJoCo / Isaac / Gazebo URDFs published, Docker'd, no ROS install needed.
- **Amazing Hand**: Pollen built the IK on **Mink** (a MuJoCo QP-IK library) and credit "MuJoCo/Mink and hand tracking demo" in the repo. **The hand has a MuJoCo model and a working IK solver.**
- `lerobot-ros` demonstrates keyboard teleop of a **simulated SO-101 under LeRobot**.

You can stand up arm + hand in MuJoCo **this week**, with no hardware.

### What sim is for — and what it is honestly not for

| Sim answers | Confidence |
|---|---|
| **Will the servos hold the hand?** Rigid-body gravity torque vs. servo limits at reach | **Good** — and it's a *pre-purchase* check on your #1 risk |
| Reachability / workspace — which side of the laptop, how close | **Good** |
| Does the adapter geometry close the kinematic chain? | **Good** — before you spend $30 and 2 weeks |
| Develop `DigitRobot`, the pose dictionary, the key-grid math | **Good** — this is the real win while you wait |
| **Does it type well?** Contact force, key actuation | ❌ **No.** Contact-rich sim2real is the hard part. |
| Structural flex of resin/PLA parts | ❌ **No.** Rigid-body only. |
| Servo backlash and compliance | ❌ **Poorly modeled** |

**Read the sag row carefully.** MuJoCo with correct masses and STS3215 torque limits will tell you whether the *servos* can hold 400g at reach. It will **not** model printed-part flex, so **treat sim sag as a lower bound.** If sim says the servos already can't hold it, you've answered Gate M3 before spending a dollar — and you'd order STS3250s instead. That's a genuinely valuable pre-purchase check that I should have proposed two turns ago.

**The rule:** sim answers *"can it reach and can it hold?"* Sim does **not** answer *"can it type?"* Never let a sim success convince you M3 passed.

---

## 4. The screen camera — decomposed (start Saturday)

This needs **a camera and a laptop.** Nothing else. Start with any webcam you own; the pipeline is identical and you swap in the 4K when it lands.

### First, the math that decides everything

| Camera | Across a 13" screen (~11.3" viewable) | vs. OCR's ~300 DPI sweet spot |
|---|---|---|
| 1080p | 1920 / 11.3 = **~170 px/in** | ❌ below |
| **4K** | 3840 / 11.3 = **~340 px/in** | ✅ **a 340 DPI scan** |

10pt text has a cap height around 0.097" → **~33 px at 4K**, right in OCR's comfort zone. At 1080p it's ~16 px and you lose.

**But nominal ≠ effective.** Lens MTF means you'll realize maybe 60–70% of that, so ~200–240 effective DPI and ~22 px cap height — *at the floor.* **4K is not luxury here; it's the requirement, and it's marginal.** Which is why you measure rather than assume.

### The ladder

| Step | Do | Exit |
|---|---|---|
| **M4.0** | Rig any webcam on an articulating arm, fixed, near-perpendicular to the screen | Stable frame, screen fills the sensor |
| **M4.1** ⭐ | **Test card.** Display a known image: a text ladder (6/8/10/12/14/18pt in the real UI font), a grid, contrast patches, 4 ArUco markers at the corners | **Report the smallest point size you can resolve.** This is your eye's spec. |
| **M4.2** | Dial the polarizer. Rotate until glare drops. Kill overhead lights, then turn them back on and re-check | Ladder result under 3 lighting conditions |
| **M4.3** | Rectify: ArUco corners → homography → flat screen image | Grid renders square; pixel↔screen mapping validated |
| **M4.4** | PaddleOCR on the rectified image | **Char accuracy % vs. known ground truth**, per point size |
| **M4.5** | Semantic: locate the password field, detect focus | Field bbox + focus boolean |
| **M4.6** | Publish the contract: `{screen_text, field_state, homography, timestamp}` over ZMQ :5556 | `screen_node` runs headless on the OPi |

**M4.1 is the gate and the whole point.** It converts "can a camera read a screen?" from a hope into a number. If the answer is "12pt and above," you know immediately whether to reach for a better lens, a closer mount, or ROI cropping — *in August, with $100 spent, while the arm is in a container.*

That test card is the same instinct you already have in OT: characterize the sensor before you engineer around it.

---

## 5. What you can do with zero hardware — the honest ramp

I never answered this. Here it is, in order, all of it startable now:

**Needs nothing at all:**
1. Ubuntu 24.04 on G2 #1 → confirm Python 3.12 → `pip install "lerobot[all]"`
2. Pin the LeRobot version across all three boxes. Write it down.
3. **MuJoCo: SO-101 + Amazing Hand + adapter.** Run the sag check. *This may change your servo order.*
4. `pytransform3d.TransformManager` → build the L2 frame graph against sim
5. `DigitRobot` skeleton against the `lekiwi_host` pattern — test it in sim
6. Author the pose dictionary in sim; refine on hardware later

**Needs one webcam (~$30, arrives in two days):**
7. **M4.0 → M4.4.** The whole screen reader, minus the 4K upgrade.

**Needs the CAD (already downloadable):**
8. Adapter v1 → JLC3DP — **after** the sim closes the kinematic chain

**The honest resequencing:** M4 and sim are both fully parallel and both start now. The arm's arrival gates *nothing* you can't already be doing. You're not waiting — you were just planning as if you were.

---

## 6. Plan amendments

1. **Add M-1 (Simulation), before M0.** Exit: arm+hand+adapter in MuJoCo; sag prediction reported; `DigitRobot` runs in sim.
2. **Gate the servo order on M-1's sag prediction.** If rigid-body sim says the 3215s can't hold it, order STS3250s. That's a question you can now answer *before* spending.
3. **Adopt `pytransform3d.TransformManager` as L2.** Not ROS. Note `lerobot-ros`/`rosetta` in the drawer as the escape hatch.
4. **M4.1 (test card) is the first real gate in the project** — before M1, before M3.
5. Keep the sim honest: kinematics and statics only. It never gets a vote on M3.
