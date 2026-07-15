# Project Digit — Specification

*Extracted from the originating Claude chat, 15 July 2026. This file is the project's decision history. It is written to stand alone: nothing here assumes access to the chat it came from.*

---

## 1. What we're building

**Digit** is a robot that sits in front of an ordinary laptop, reads its screen through a camera, and operates its keyboard and trackpad with a small anthropomorphic hand. It installs nothing on the target machine and makes **no electrical contact with it whatsoever**.

**Two goals, both real, in this order:**

1. **Learning.** Hands-on with imitation learning, VLA models, visual servoing, sim2real, and multi-DOF coordination. This is the primary driver — the project is deliberately built rather than bought.
2. **Practical.** A robot that can log into, and operate, machines nobody will let you install software on.

**Who it's for:** Scott Francis, initially as a personal build. The eventual deployment context is OT/industrial — refinery control consoles, HMIs, and regulated environments where the air gap is the point.

### The wider target: middle-to-end problems

*Added 2026-07-15, during the lift into Claude Code. Broader than the framing above, and load-bearing.*

Typing on a laptop is not the product. It is the **first tractable cut at a class of problem**: there is a large installed base of systems that cannot be modernized — *physically*, not politically.

**The clarifying example is a light switch in a historic home.** It can't be replaced without damaging the home. The constraint isn't budget, and it isn't politics — it's the building itself. No amount of willingness changes it. If you want modern automation on that switch, there is exactly one path: meet it where a human meets it, at the physical control.

That switch has cousins everywhere. A valve with no actuator and no place to put one. A console whose vendor dissolved a decade ago. A panel that a compliance boundary forbids you to touch. In each case the *decision* problem is solved — modern AI knows what to do — and the *reach* problem is not.

We call these **middle-to-end** problems. The gap isn't the last mile to the user; it's the gap between a modern brain and a legacy system's physical controls.

**Why typing is the first rung.** A laptop keyboard is the version of this problem with a **crisp, machine-checkable success signal** — the screen tells you immediately whether you got it right, character by character, and the robot can correct itself. A light switch gives you a room that got brighter; a valve gives you a number that moves minutes later. Typing is the easy-access case, and its success signal is why it comes first — not because typing is the point.

**And it generalizes.** Position a fingertip within ±5 mm, actuate cleanly, verify visually, retry on failure: that loop is the same whether the target is a key, a switch, or a valve handle. The keyboard just grades your homework while you learn it.

**Consequence for §1's goal ordering:** "learning first, practical second" doesn't mean the practical goal is small. The capability generalizes past this specific robot; typing is simply the rung currently within reach.

### The acceptance bar: reliability, not speed

*Added 2026-07-15, during the lift into Claude Code.*

Digit is not competing with a human operator's typing speed. Wherever this lands, a human can already do the task faster than the robot will — that was never the argument. The robot's case is that it will do the task **at all**, in places and at times a human won't, and **without being watched**.

That sets the bar, and it is not throughput:

- **Success = reliability and unattendedness.** A slow robot that always works beats a fast one that needs babysitting — babysitting is the original problem wearing a hat.
- A robot that must be supervised hasn't removed the friction. It has moved it.
- Where reliability and speed conflict in a design decision, **reliability wins**, and the conflict gets recorded here rather than split down the middle.

### The original vision, and how it changed

The project was first described as *"a robot with three hands, approximately 12 fingers, and one eyeball."* That framing survives in spirit but not in specification:

- **"One eyeball"** → kept, and multiplied to three cameras — but the *screen* eye (CAM-2) turned out to be the hard one, not the hand eye.
- **"12 fingers"** → **8 DOF across 4 fingers.** A keyboard rewards precise positioning and a clean vertical poke, not grasping dexterity. The honest justification for multiple fingers is **chording** (R4), which needs 2–3 independent fingers, not twelve.
- **"Three hands"** → **one hand on one arm.** Two effectors were considered (one for keyboard, one for cursor); one hand doing both is simpler and is what a human does.

Starting point was to be a mouse jiggler, then keyboard/password entry. **The jiggler was dropped** — one already exists in hardware, and the learning is downstream of it.

### Why physical rather than a software agent

Software computer-use agents (Anthropic Computer Use, ChatGPT Agent, Google Mariner) already solve the *decision* problem, and they inject actions through the operating system. **If you can install software on the target, use one of those — it is ~100× cheaper and more reliable.** Physical actuation earns its place only where the software path is closed:

- Locked corporate laptops (no install rights)
- **Pre-OS screens** — BitLocker/FileVault/BIOS prompts, where no OS-level agent can exist
- **OT/industrial HMIs** — refinery consoles, SCADA, PI/AVEVA panels, medical devices
- Air-gapped and regulated environments where the boundary is the whole point
- Hardware-in-the-loop QA (testing the real HID path)
- Embodied-AI research with a crisp, machine-checkable success signal

---

## 2. Who is building it (this drove hardware selection)

Recorded because it is a genuine project constraint, not background colour:

| Strength | Implication |
|---|---|
| Assembly from detailed, complex instructions | Kit builds are fine. Tendon threading and 16-motor ID'ing are **not** disqualifying. |
| Basic soldering, small-board circuits | Servo buses and driver boards are fine |
| 40 years engineering; embedded systems; RK3588/RKNN; OT (ISA-18.2, PI historian); computer vision | The RKNN screen node is cheap for this builder specifically |

| Weakness | Implication |
|---|---|
| **Fabricating enclosures, mounts, brackets** | **Buy mounts. Order printed parts. Never fabricate.** |
| Basic, non-precision tool shop | Print-on-demand (JLC3DP/Craftcloud) for any custom part |
| Wire-harnessing multiple boards into an enclosure | Prefer integrated, USB-attached devices over harnessed assemblies |

**The governing rule that emerged: any part needing a custom bracket, flange, or harness is a red flag. Assembly = yes. Fabrication = no.**

---

## 3. Requirements

### Functional
- **R1** — Operate an arbitrary, unmodified laptop: keyboard and trackpad
- **R2** — Read screen state through a camera only
- **R3** — Type a password at a login prompt and confirm success
- **R4** — **Chording**: Shift+key, Ctrl+Alt+Del, Cmd+Tab. *This is the sole justification for a multi-finger hand.*
- **R5** — Detect and correct its own typing errors (verify → backspace → retry)
- **R6** — Two vision feeds minimum: one for hand feedback, one for the screen

### Constraints
- **C1** — **100% electronic air gap. Absolute.** No capture card, no USB, no video-out tap. Photons only. *This is the project's reason to exist and is not negotiable for convenience.*
- **C2** — Minimum fabrication (see §2)
- **C3** — Learning value beats time-to-working-robot where they conflict
- **C4** — Build from hardware on hand where possible
- **C5** — Budget sensitivity: ~$800–900 accepted; ~$5,600 rejected

### Non-functional
- Position accuracy at the keyboard plane: **±5 mm** (keycaps ~14 mm on 18–19 mm pitch; half-pitch = ±9 mm is the absolute miss threshold)
- Control loop: 30 Hz visuomotor; 1–2 Hz semantic (screen)
- Deployment target: eventually appliance-sized and portable
- **Reliability, not speed, is the acceptance bar** (added 2026-07-15 — see §1, "The acceptance bar"). Unattended correctness is worth more than throughput, and any design trade between the two resolves toward reliability.

---

## 4. Architecture

### Layer stack — L3 is the swap point

| Layer | Responsibility | Deliverable at this level |
|---|---|---|
| **L5 Task** | Agent: what to type and why | It does tasks |
| **L4 Verification** | Screen read → did it work? → retry | It types *reliably* |
| **L3 Control** | **scripted ⇄ ACT ⇄ VLA** | It types / it *learns* to type |
| **L2 Registration** | Frame graph: camera↔workspace↔arm↔keygrid | It touches a *named key* |
| **L1 Motion** | IK, `move_to()`, `poke()`, `set_pose()` | It moves |
| **L0 Actuation** | Arm bus + hand bus | Servos respond |

**L3 satisfies one interface — observation in, `(joint_targets, pose_index)` out — for all three implementations.** This is what makes "start scripted, learn later" a real plan rather than a rewrite.

### Device separation (ADR-001)

**Principle: separate by loop rate and failure domain, not by device type.**

| Node | Hardware | Owns | Rate |
|---|---|---|---|
| `digit_host` | **HP EliteDesk 800 G2 DM #1**, Ubuntu 24.04 | Arm bus, hand bus, CAM-1 wrist, CAM-3 overhead | 30 Hz |
| `screen_node` | **OrangePi 5 Plus** (RK3588) | CAM-2 + polarizer, RKNN OCR | 1–2 Hz |
| brain | **GPU workstation** (Ryzen 9 7945, 64 GB, RTX 4500 32 GB) | Policy, recording, NVENC, training, agent | 30 Hz infer / offline train |
| spare | **EliteDesk 800 G2 DM #2** | Cold spare + staging | — |

Transport: **ZMQ**, modelled on LeRobot's `lekiwi_host` pattern. `digit_host` on :5555, `screen_node` on :5556.

**All nodes sit on the same LAN as the GPU box.** Three consequences that make the split work:

1. **The bench box needs no GPU — and it can't have one.** The EliteDesk Desktop Mini has no PCIe slot, so remote inference is mandatory, not optional. **Action chunking makes it free:** ACT predicts a chunk of ~50 future actions per forward pass, so at 30 Hz that's one inference every ~1.7 s, not 30 per second. Network latency is noise at that timescale.
2. **LAN latency additionally makes *synchronous* inference affordable** — which preserves **ACT's temporal ensembling** (query every timestep, average overlapping chunk predictions). That's a measurable smoothness win that a WAN hop would have cost.
3. **Encoding moves to the GPU box's NVENC.** LeRobot encodes episodes to MP4, and modern codecs on a Skylake CPU are slow. With the GPU box running the client and the recording, the Desktop Mini's ugliest limitation disappears.

**Two rules this rests on:**
1. **Anything sharing a 30 Hz timestamp is co-located.** Servos and visuomotor cameras live on one box with one clock. Splitting them puts clock skew into the training dataset — the quiet killer of imitation learning.
2. **CAM-2 never enters the policy observation.** It feeds the agent/verify loops only. Pipe it into ACT and it acquires a timestamp contract with the servo loop, and the whole separation collapses. *Write this in the `DigitRobot` docstring.*

**Corollary:** NTP is sufficient, *only because* nothing cross-box shares a 30 Hz timestamp. If that changes, it's PTP territory — which is a reason it shouldn't change.

**Why the split, precisely:** the GPU box will be busy training and serving an LLM. GPU jobs cause CPU scheduling jitter, and a soft-realtime servo loop sharing that box will stutter unpredictably. **The G2's value is that it is quiet and uncontended, not that it is fast.** This holds regardless of physical proximity.

---

## 5. Hardware — final selections

| Item | Choice | Cost |
|---|---|---|
| Arm | **SO-101, assembled, 12 V follower** | ~$500 |
| Hand | **Amazing Hand (Pollen Robotics), LEFT** | **$89** |
| Screen cam | 4K USB, MJPEG | ~$100 |
| **Polarizer** | Rotatable linear, for CAM-2 lens | ~$30 |
| Cams 1 & 3 | 2× **different-model** USB | ~$60 |
| Mounts | Articulating arms, clamps, powered USB hub | ~$165 |
| Adapter | SO-101 ↔ Amazing Hand wrist plate, print-on-demand | ~$30 |
| Compute | 2× SFF mini PCs, OrangePi 5+, GPU workstation | on hand |
| | **Total** | **~$800–900** |

### Why the Amazing Hand
- **$89**; 8 DOF (4 fingers × 2: flexion/extension + abduction/adduction via differential drive)
- ~400 g, **all actuators internal to the palm**
- **Zero tendons** — ball-joint linkages, explicitly cable-free
- Kit ships **the printed parts**, 8× Feetech SCS0009, XIAO driver board, linkages, fasteners, PSU, tools → assembly, not fabrication
- Feetech serial bus — **same family as the arm's STS3215**; one servo ecosystem
- Ships MediaPipe webcam hand-tracking teleop → **deletes a $3,500 Paxini glove from the BOM**
- Pollen Robotics was acquired by Hugging Face → same ecosystem as LeRobot

### Software stack
- **LeRobot** (needs Python 3.12+, PyTorch 2.10+; Ubuntu 24.04 ships 3.12 natively). **Pin one version across all three boxes.**
- **`pytransform3d.TransformManager`** as L2 — tf2's frame graph without ROS
- **MuJoCo + Mink** for simulation (Pollen built the hand's IK on Mink)
- **PaddleOCR** for the fast text-verify loop; a VLM only for occasional semantic layout
- ACT for L3; policy runs on the GPU box, inference over LAN

---

## 6. Key design decisions

### D1 — Pose quantization *(the decision the project rests on)*

Typing uses ~10 discrete hand poses: `home`, `index`, `middle`, `pinch`, `chord_shift`, `chord_ctrl`, `salute`, `flat`, …

Author them once as static servo targets. The action space then collapses:

- **Naive:** 5 arm DOF continuous + 8 hand DOF continuous = 13-D continuous → **500–2,000 demonstrations**
- **Quantized:** 5 arm DOF continuous + 1 categorical (10 poses) ≈ gripper-class → **50–200 demonstrations**

**You get real fingers, real chording, real anthropomorphic contact at gripper-class data cost.** Reversible: un-quantize later for dexterity research, same hardware.

It also dissolves an ergonomic trap — you can't drive a leader arm with one hand while gesturing at a MediaPipe camera with the other. With authored poses, you teleoperate only the arm.

### D2 — Air gap is absolute; the polarizer is the enabler

**LCD panels emit linearly polarized light by construction** — the polarizer is the last layer of the panel stack. Ambient glare off the cover glass is not polarized the same way. A rotatable linear polarizer on the lens passes the screen's emission and attenuates room reflections. Standard machine-vision practice; maximum rejection at 90° between axes.

**Resolution is the binding constraint, and it is marginal:**

| Camera | Across a 13" screen (~11.3" viewable) | vs. OCR's ~300 DPI sweet spot |
|---|---|---|
| 1080p | ~170 px/in | ❌ fails |
| **4K** | **~340 px/in** ≈ a 340 DPI scan | ✅ but see below |

10 pt cap height ≈ 0.097" → ~33 px at 4K nominal. **Lens MTF costs 30–40%**, so ~220 effective DPI and ~22 px — *at the OCR floor*. **4K is the requirement, not a luxury.**

### D3 — No ROS for v1

LeRobot is the substrate to be learned and is deliberately not ROS. MoveIt2 plans around obstacle fields; the workspace is a flat keyboard. `ros2_control` solves hard-RT; this needs soft. The three-node ZMQ split is ~200 lines; ROS 2 is a distribution.

**What ROS has that we'd miss is `tf2`** — this project is full of timestamped, drifting coordinate frames. **Answer: `pytransform3d.TransformManager` — tf2's frame graph in pure Python.** Steal the idea, skip the distribution.

**Not a one-way door.** `lerobot-ros` (ycheng517) bridges any `ros2_control`/MoveIt2 arm into LeRobot's full stack — tested on Jazzy, Python 3.12, and ships a *simulated SO-101* teleop demo. `rosetta` converts rosbag2 ↔ LeRobot datasets. Parked for a possible OT deployment.

### D4 — Simulation before hardware (M-1)

Both models exist: SO-101 has published MuJoCo/Isaac/Gazebo URDFs; the Amazing Hand's IK is built on **Mink**, a MuJoCo QP-IK library.

| Sim answers | Confidence |
|---|---|
| **Can the servos hold the hand at reach?** (rigid-body gravity torque vs. servo limits) | **Good — and it's a pre-purchase check on the #1 risk** |
| Reachability; which side of the laptop; adapter closes the kinematic chain | Good |
| Develop `DigitRobot`, pose dictionary, key-grid math while blocked on shipping | Good |
| **Does it type well?** (contact force, key actuation) | ❌ **No** |
| Printed-part structural flex; servo backlash/compliance | ❌ **No** |

**Rule: sim sag is a LOWER BOUND. Sim answers "can it reach and hold," never "can it type." Sim never gets a vote on Gate M3.**

### D5 — Left-handed Amazing Hand

Ordered LEFT. Stated reason: mirror-teleop rig (his keyboard under his right hand, robot's keyboard under its left). Actual dominant reason: **the right hand was backordered.**

**The mirror reasoning has a chirality bug, recorded so it isn't rediscovered:** QWERTY is not mirror-symmetric. A reflection correctly flips handedness (right→left ✓) but also flips the layout — press **Q**, and the mirrored position lands on **P**.

**The fix, which is the split he was half-reaching for:** mirror the *pose* (intrinsic finger config in the hand's own frame — negate X on the landmarks), never the *position* (driven by the arm from absolute key coordinates).

**Where the rig genuinely shines:** as a **pose-authoring instrument**. Type naturally on a prop keyboard, let MediaPipe mirror to the hand, cluster the captures into the 10 canonical poses. The dictionary then comes from real human typing rather than guesses.

**Consequence — affects a purchase:** the repo notes fingers are common to both hands but *some parts are symmetrical*, R-prefixed vs **L-prefixed**. **The wrist adapter must be designed against the L geometry.** Also: the assembly guide is written for a right hand — servo IDs are unchanged, but every photo shows the other hand.

### D6 — Prototype distributed, collapse later

Three boxes now; a single Jetson/Orin/PC eventually. **This ordering is deliberate:** ZMQ is transport-agnostic, so `tcp://host:5555` → `tcp://127.0.0.1:5555` is a config change. **Collapsing a distributed system is easy; splitting a monolith is hard** — network boundaries force honest interfaces.

**M4 picks the deploy box, not us, not now.** The only binding number is the VLM's memory (air-gapped ⇒ no API fallback):

| M4 outcome | Box | Cost |
|---|---|---|
| PaddleOCR suffices | **OrangePi 5+ — already owned** | $0 |
| ≤3B VLM | Orin Nano Super 8 GB | $249 |
| **7B VLM** ← current bet | **Orin NX 16 GB** | **$599** |
| 30B+ | AGX Orin 64 GB / Thor | $1,999 / $3,499 |

The Nano is characterized as *power-limited, single-model*; the NX is the answer for *running two models in parallel* — which is ACT + VLM, i.e. us.

**Known catch:** collapsing recreates the GPU contention the split was designed to avoid. Two mitigations: the loops **interleave naturally** (type ~1 s → read screen once → decide), which must be *designed for*, not assumed; and CPU isolation for the servo thread (`isolcpus`, `SCHED_FIFO`). **Production box count is not 1 by decree** — two SBCs in one enclosure is a legitimate answer.

---

## 7. Tried and ruled out

| Option | Why not |
|---|---|
| **Software computer-use agent alone** | Violates C1. But **the brain is reused**: an agent's action space *is* mouse+keyboard; an adapter routes `click(x,y)` to gantry/arm moves. |
| **Tapster** (buy the rig) | Closest prior art — delta + camera + CV + GRBL, by Selenium/Appium's creator. Fastest path to working. **Rejected: this is a build/learning project.** |
| **Gantry / repurposed 3D printer** | Objectively better for typing (rigid, sub-mm, no servoing needed). **Rejected: wrong vibe — teaches least.** |
| **Solenoid array (1/key)** | Needs a custom jig per layout; violates R1 ("ANY laptop") |
| **SO-101 + LEAP Hand** | **Physics.** SO-101 payload = 400 g. Validated pairing data: LEAP = 0.5 kg hand + 0.5 kg adapter = **1.0 kg**. Not close. |
| **LEAP Hand (any arm)** | Fishing-line tendon threading, three confusable screw types, 16 motors ID'd individually. Naming chaos: v2 ($200 demo) vs V2 Advanced ($3,000) vs integrator ($4,550). ROBOTIS bundles ship **unassembled**. |
| **OpenArm ($2,800–3,500) + Orca Hand (~$2,000)** | Technically the right answer — LeRobot-native, ±1–2 mm, 1.5 kg payload, Orca natively compatible, assembled available, Linux-only CAN. **Rejected on cost (~$5,600).** **Retained as the M3 pivot.** |
| **AgileX PiPER ($2,499)** | 0.1 mm repeatability would erase the precision problem entirely. **Rejected: not in LeRobot's supported list** — integration work before any learning. Would be the pick if the goal were "make it work." |
| **Capture card / HDMI tap** | Violates C1 absolutely |
| **JetBot (Jetson Nano)** | JetPack 4.6 / Ubuntu 18.04 / **Python 3.6**; LeRobot needs 3.12+. Not a bridgeable gap. Retired. |
| **ROS 2 for v1** | See D3 |
| **Paxini Gen3 teleop glove ($3,500)** | MediaPipe webcam tracking ships with the hand |
| **Continuous MediaPipe hand teleop** | Pose quantization removes the need; also conflicts ergonomically with driving a leader arm |
| **Low-profile GPU in the bench box** | EliteDesk **Desktop Mini has no PCIe slot**. Foreclosed. (An SFF would have kept it open.) |
| **Mouse over trackpad** | Unbounded surface, drifts, needs re-centering. Trackpad is bounded 2D. |

---

## 8. Security & privacy rules

- **The air gap is the security property.** No electrical contact with the target, ever. A camera watching a screen is passive and installs nothing.
- **Credentials live in a proper secret store on the controller — never in source.**
- **The whole point of physical actuation: the secret never enters the target's software stack.** No synthetic HID, no injected keystrokes, no agent process on the target.
- Deployment context is OT/regulated. Treat any target's screen contents as sensitive.
- **Do not disturb the GPU box's resident model.** It runs a single resident LLM deliberately, to avoid eviction thrash, and other tuned workloads depend on it. The fast verify loop (PaddleOCR) stays off the GPU box entirely; only occasional semantic calls touch the resident model.
- Safety: read the arm's safety guidance before power-on. Fasten it down. Know where the e-stop is.
- **Limits on what the agent may decide to do: deferred, not declined** *(2026-07-15)*. Asked directly during the lift interview whether the AI should be constrained — to named tasks only, to never typing on a screen it can't read, to nothing beyond authentication (no acknowledging alarms, no setpoints), to a human present with an e-stop — the answer was **no hard rules at this time; progression instead**. This is a deliberate choice for the current phase, in which the hand pokes a test laptop on a bench. It is recorded so it doesn't later read as an oversight. Everything else in §8 stands unchanged. **Revisit before Digit is pointed at a console anyone depends on** — the M9 agent brain (§11) is the natural trigger, and `CLAUDE.md` obliges Claude to raise it.

---

## 9. Open questions

| # | Question | Resolves at |
|---|---|---|
| **Q1** | **Do the Amazing Hand's TPU fingertips register on a capacitive trackpad?** TPU is not conductive. May need a conductive fingertip, grounded stylus held by the fingers, or a conductive coating. **R1 depends on this and it is not yet answered.** | M2 — testable with the bare hand |
| **Q2** | Does the sag pass? 400 g hand on a 400 g-rated arm, zero margin | M-1 (sim, lower bound) then **M3** |
| **Q3** | Smallest point size CAM-2 can resolve, across 3 lighting conditions? | **M4.1** |
| **Q4** | Does a community SO-101 ↔ Amazing Hand adapter exist? (Check AmazingHand GitHub issues + LeRobot Discord `#so-arm`) | Week 0 |
| **Q5** | Will a vendor build the follower with **STS3250** servos? | Before ordering |
| **Q6** | Is the GPU box physically near the bench? (Doesn't change the split — the isolation argument stands regardless) | — |
| **Q7** | Does the `zmq` camera bug (lerobot issue #3330) affect us? Probably not — `digit_host` publishes robot state, not ZMQ cameras | Before depending on it |
| **Q8** | Which LeRobot version to pin across all three boxes? (`0.5.x` at time of writing) | M0 |
| **Q9** | Does removing the SO-101 gripper assembly reclaim usable payload budget, or is it already netted out of the 400 g? | M3 |

---

## 10. Deferred / out of scope

- **M10 — OrangePi as policy host.** Untethered appliance; RKNN-accelerated key detection. *This is the most familiar, most comfortable work in the project, which makes it the most tempting substitute for the hard unfamiliar work. Explicitly parked until M9 passes.* **The OPi runs perception, never policy.**
- Un-quantized continuous 8-DOF hand control (dexterity research)
- ACT → foundation VLA (SmolVLA / OpenVLA / π0)
- ROS 2 integration (only if an OT deployment demands it)
- Deploy-box purchase (M4 decides — see D6)
- Bimanual
- Sim pretraining at scale (10k+ episodes) — unnecessary once poses are quantized
- The physical mouse jiggler — **already solved, dropped from scope**

---

## 11. Milestones

| ID | Milestone | Exit criteria | Effort |
|---|---|---|---|
| **M-1** | **Simulation** | Arm + hand + adapter in MuJoCo; **sag prediction reported**; `DigitRobot` runs in sim | — |
| M0 | Procure & prep | Orders placed **incl. adapter**; Ubuntu 24.04 + LeRobot on G2 #1; version pinned | 4h |
| M1 | Arm bring-up | Leader→follower mirrors; 10 min, no overheat; calibration saved | 6h |
| M2 | Hand solo | 10 named poses on its own bus; telemetry logging; **Q1 answered** | 8h |
| **M3** ⭐ | **Marriage + sag GATE** | Hand mounted; `DigitRobot` v1; **sag measured at 3 reaches** | 10h |
| **M4** ⭐ | **Screen reader** *(parallel — starts now)* | Login prompt + text field, 3 lighting conditions, ≥95% char accuracy | 16h |
| M5 | Error budget | 50-point error map; systematic vs. random classified; **laptop moved into the good zone**; test both sides | 8h |
| M6 | Visual servoing | Land on commanded key center, 20/20 | 12h |
| M7 | Scripted typist | 16-char password 10/10; one real chord | 12h |
| M8 | ACT | 50–200 demos; policy matches scripted | 20h |
| M9 | Agent brain | "Log into X" end-to-end | 12h |

**~110 h to M9.** At 6 h/week ≈ 18 weeks.

### Sequencing rules
1. **M4.1 (the test card) is the first real gate in the project** — before M1, before M3. It converts "can a camera read a screen?" into a number, in August, for $100, while the arm is still shipping.
2. **M-1 and M4 are fully parallel and both start now.** The arm's arrival gates nothing.
3. **Gate the servo order on M-1's sag prediction.** If rigid-body sim says the STS3215s can't hold it, order STS3250s instead.
4. **The adapter is not blocked on parts.** Both CADs (SO-101 wrist STLs; AmazingHand **L** geometry) are open-source and downloadable now. But **order it after M-1 closes the kinematic chain in sim** — the sim check costs nothing and a re-spin costs $30 and two weeks. *(This resolves a conflict between two companion docs: `project-plan.md` §2 says order it in Week 0; `design-review.md` amends that to sim-first. Sim-first wins.)*
5. **Do a collapse rehearsal at M6, not M10** — run `digit_host` and the policy client both on the GPU box over localhost, see what breaks. One afternoon; tests the contention question that decides the deploy box.
6. **Long-lead item is the arm.** Everything else is Amazon-speed. Order it first, once rule 3 is answered.

### M4 decomposition (startable with any webcam)
| Step | Do | Exit |
|---|---|---|
| M4.0 | Rig any webcam, fixed, near-perpendicular | Stable frame, screen fills sensor |
| **M4.1** ⭐ | **Test card**: text ladder (6/8/10/12/14/18 pt in the real UI font), grid, contrast patches, 4 ArUco corners | **Report smallest legible point size** |
| M4.2 | Dial the polarizer; lights off, then on, re-check | Ladder result × 3 lighting conditions |
| M4.3 | Rectify: ArUco corners → homography | Grid renders square |
| M4.4 | PaddleOCR on rectified image | **Char accuracy % per point size** |
| M4.5 | Semantic: locate password field, detect focus | Field bbox + focus boolean |
| M4.6 | Publish `{screen_text, field_state, homography, timestamp}` on :5556 | `screen_node` headless on the OPi |

---

## 12. Risk register

| Risk | P | Impact | Response |
|---|---|---|---|
| **Payload sag** (400 g on 400 g) | High | High | M-1 predicts (lower bound); M3 decides. Mitigations: laptop close to base; **the hand rests on the keyboard while typing — not a static cantilever**; thin adapter; remove gripper; 12 V servos; **STS3250 upgrade**. **Pivot: OpenArm (~$3k) — hand, cameras, screen reader, and code all transfer; sunk cost = $89.** |
| **"Forward-stretch servo death"** — documented failure mode: the servo dies specifically when stretched forward under load | Med | High | Documented fixes: 3D-printed support block, **lower the P gain**, higher-current supply |
| **CAM-2 unreadable** | Med | High | **ROI cropping** (4K cropped to a field has plenty of pixels — no new hardware). Then optics before cameras. **The air gap is never the thing that gives.** |
| **Q1: TPU on capacitive trackpad** | Med | Med | Conductive fingertip / gripped stylus / coating. Test at M2 with the bare hand. |
| Accuracy worse than ±4 mm | Med | Med | Visual servoing (M6) converts accuracy→repeatability |
| Adapter fit wrong | Med | Low | One re-spin budgeted ($30, 2 wk). Design against **L** geometry. |
| STS3250 retrofit cracks PLA | Med | Med | 3250 is wider, needs force; one builder used a hammer. **Order with 3250s, or buy resin parts.** |
| Scope creep into the OrangePi | **Med** | Med | §10. Write "M10" on a card, put it in a drawer. |

---

## 13. Traps (harvested from builders who paid for them)

1. **Two identical webcams break `lerobot-record`** — USB paths get reassigned, crashing recording every ~5 episodes. **Three different models, or pin by serial.**
2. **Don't watch the robot while demonstrating.** A builder's ACT policy failed because he glanced at the follower during recording — feeding himself information the cameras never saw. Watch the feed.
3. **Consistent `--robot.id` forever.** Calibration files are keyed on it.
4. **Visualize every dataset before training.** Most LeRobot failures are data/hardware alignment, not the model.
5. **A bumped laptop silently invalidates the homography.** Re-detect fiducials every N actions, or put an IMU on it.
6. **STS3215s overheat on long sessions.** 5 min rest per ~100 episodes. Thermal drift is accuracy drift.
7. **Don't merge the servo buses.** STS ≠ SCS protocol class. Two ports, two devices.
8. **Clamp everything.** 2 mm of bench shift invalidates the whole error map.
9. **Triple handedness flip.** MediaPipe reports handedness *assuming a mirrored/selfie image*; plus the deliberate R→L transform; plus the AmazingHand software's own L/R flag. **Three flips is odd. Don't reason about signs — extend your right index and assert the robot's left index extends.**
10. **Don't power the hand's servos from USB.** External 5 V / 2 A jack supply.
11. **Force MJPEG on every camera**, and throttle CAM-2 to 1–2 fps. Raw 4K alone is ~4 Gbps and Skylake shares one USB 3.0 controller.
12. **50 episodes is a floor, not a target.** A comparable build's loss curve was still descending at 130.

---

## 14. Definition of done (v1 / M9)

The robot sits in front of a laptop it has never touched, with no electrical connection of any kind. You say *"log into the VPN."* A camera reads the screen. An arm and an eight-DOF hand type the password, press Enter, and confirm the desktop appeared — correcting their own typos along the way.

**Two pieces of this are genuinely unpublished** and are the intended write-up:
1. Reading a laptop screen through nothing but photons, well enough to drive an agent.
2. Quantizing a dexterous hand's pose space down to gripper-class data cost.

---

## 15. Companion documents

| File | Contents |
|---|---|
| `docs/primer.md` | Background: why physical, prior art (Tapster, Mercury X1), the VLA/agent landscape, the full option space |
| `docs/build-guide.md` | The build: BOM, `DigitRobot` sketch, phases, air-gap eye |
| `docs/project-plan.md` | Milestones, gantt, gates, risk register, Week 0 checklist |
| `docs/adr-001-device-separation.md` | Device architecture and its rationale |
| `docs/design-review.md` | Layer stack, ROS decision, simulation approach, M4 decomposition |

**Superseded, deliberately not carried over** (their decisions are recorded in §7): an early SO-101 + stylus build plan (no hand), and an OpenArm + Orca startup guide (rejected on cost — the pivot detail is preserved in §7 and §12).
