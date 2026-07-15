# The Physical Computer Operator — A Primer & Getting-Started Kit

*A robot that sits in front of any standard laptop and drives its keyboard, mouse/trackpad, and reads its screen — no software installed on the target.*

---

## 0. The thesis, up front

You're building a **physical agent for the last mile of computer use**. The AI world has spent the last 18 months solving the *decision* problem — Anthropic's Computer Use, OpenAI's Operator (now folded into ChatGPT Agent), Google's Mariner all take a screenshot, reason, and emit `move mouse / click / type` actions. But every one of them injects those actions through the **operating system** (a synthetic HID event, an OS API call). Your project rips out that last layer and replaces it with **atoms**: a servo, a solenoid, a fingertip.

That sounds like a downgrade, and 95% of the time it is. But there's a specific 5% where it's the *only* thing that works, and it happens to sit right in your wheelhouse (locked-down corporate laptops, OT/industrial HMIs, pre-boot login screens, air-gapped regulated environments). That 5% is your "why." Section 3 is honest about the tradeoff so you scope it right.

The good news: the decision brain is **already built and free**. A computer-use agent's action space *is* mouse + keyboard. That makes it a near drop-in brain for a physical actuator — you write an adapter that turns "click (x,y)" into gantry moves instead of OS events. More on that in §6.

---

## 1. The one decision that shapes everything: decouple brain from hand

Split the system into three subsystems and never let them bleed together:

| Subsystem | Job | "Playful spec" | Hard part? |
|---|---|---|---|
| **Eye** | Perceive screen + workspace state | "one eyeball" | Medium |
| **Brain** | Decide the next action | (implicit) | **Already solved** — reuse an agent/VLA |
| **Hand** | Physically actuate keys + cursor | "three hands, 12 fingers" | **This is the novel, hard part** |

The whole art of this project is: make the **hand dumb and reliable first**, make the **brain dumb and deterministic first**, prove the closed loop end-to-end on the trivial task (the jiggler), and only *then* swap in smarter brains and more general hands. Every subsystem has a clean interface so you can upgrade one without touching the others.

---

## 2. Reframing your spec → the pragmatic MVP

Your "three hands, ~12 fingers, one eyeball" is a great north star, but it over-indexes on anthropomorphism. Here's the translation to what the task actually needs:

- **"One eyeball"** → keep this. One fixed **overhead camera** looking down at the keyboard/trackpad, plus (optionally) a way to read the *screen* (camera or capture card — §8). One eye is genuinely enough for a planar workspace.
- **"12 fingers"** → you need **one or two actuated fingertips**, not twelve. A keyboard doesn't reward dexterity; it rewards a precise XY position and a clean vertical poke. Twelve fingers (a dexterous hand) is a *later* research flex, not the MVP (§7).
- **"Three hands"** → in practice, **two effectors**: one for the keyboard, one for the cursor. You can even do it with a single effector that services both surfaces.

So the honest MVP is: **one camera + a 2-axis motion stage + one poking finger.** That is essentially a Tapster or a repurposed pen-plotter/3D-printer. The humanoid version is real and worth pursuing — but as v3, not v1.

---

## 3. Why physical at all? (the honest version)

**Build the robot only when you cannot touch the target's software.** If you *can* install anything, a software computer-use agent is 100× cheaper, faster, and more reliable — don't build hardware. Physical actuation earns its keep in these cases:

- **Any machine, zero install** — locked-down corporate laptops with no admin rights, kiosks, demo stations, someone else's device you're not allowed to image.
- **Pre-OS / login / full-disk-encryption screens** — the exact "type the password to log in" milestone you named. No OS-level agent exists yet at the BitLocker/FileVault/BIOS prompt. A physical typist does.
- **OT / industrial HMIs** — refinery ops consoles, PI/AVEVA panels, ISA-style alarm stations, SCADA HMIs, medical devices, avionics. These are machines nobody will *ever* let you install an agent on, and they're the builder's domain. This is the strongest legitimate case.
- **Air-gapped / regulated environments** — where the security boundary is the whole point and injecting synthetic HID or software is a non-starter.
- **Hardware-in-the-loop QA** — testing the *actual* physical HID path, key debounce, real touch latency. This is literally why device-test-farm robots (Tapster, keyboard testers) exist.
- **Keep-alive / presence** — a physical mouse/trackpad nudge that no software policy can detect or block (your M0 jiggler).
- **Embodied-AI / VLA research** — a clean, bounded, infinitely-repeatable manipulation task with a crisp success signal. Great research substrate.

The tradeoff, stated plainly: physical adds calibration drift, mechanical failure modes, ~10–100× slower action rates, and a repeatability budget you must engineer for. Accept it only for the reasons above.

---

## 4. System architecture

```mermaid
flowchart TB
    subgraph TARGET["TARGET LAPTOP (untouched — no software installed)"]
        SCREEN["Screen"]
        KB["Physical keyboard"]
        TP["Trackpad / mouse"]
    end

    subgraph EYE["EYE — perception"]
        CAM["Overhead camera<br/>(workspace + keys)"]
        SCAP["Screen readout<br/>camera OR HDMI/USB capture"]
    end

    subgraph BRAIN["BRAIN — decision (pluggable)"]
        PERC["Screen-state parser<br/>(VLM / OCR / YOLO)"]
        POL["Policy<br/>deterministic → agent → VLA"]
        ADAPT["Action adapter<br/>click/type → motion commands"]
    end

    subgraph HAND["HAND — actuation"]
        MOTION["Motion stage<br/>(gantry / arm)"]
        Z["Z-poker + finger<br/>(solenoid/servo, capacitive tip)"]
    end

    SCREEN --> SCAP
    KB --> CAM
    TP --> CAM
    SCAP --> PERC
    CAM --> PERC
    PERC --> POL --> ADAPT --> MOTION --> Z
    Z -->|"presses key / touches trackpad"| KB
    Z -->|"touches"| TP
    Z -.->|"physical result changes screen"| SCREEN
    SCREEN -.->|"closed-loop verify"| SCAP
```

The dotted lines are the closed loop: the hand changes the screen, the eye sees the change, the brain verifies and corrects. Get that loop closed on a *trivial* action before adding intelligence.

---

## 5. Prior art you can stand on

You were right that people have started this. Nobody has shipped the fully general "VLA-driven operator for arbitrary laptops," so the frontier is genuinely open — but the building blocks are mature:

- **Tapster Robotics** — the closest existing thing. A delta robot with a 16 MP USB camera, computer vision, GRBL firmware, taps/swipes touchscreens *and presses physical buttons*, ±0.6–0.9 mm repeatability. Built by Jason Huggins (creator of Selenium and Appium). Open-source hardware (Tapster 2, BSD) plus a commercial line. This is your reference design and possibly your v1 chassis.
- **Elephant Robotics "Mercury X1" typing demo** — a 7-DOF arm with a wrist camera that uses STag markers + OpenCV to localize a keyboard and type on it. Direct proof of the vision→key-coordinate→press pipeline on a real keyboard.
- **MyPalletizer "poetry typing" robot** — a 4-axis arm typing on a keyboard using a hand-built **virtual key grid**: home-row as origin, ~18 mm key pitch, explicit per-row stagger offsets. This is exactly the keyboard-model math you'll write.
- **Industrial keyboard-test rigs** — decades of patents on solenoid/pneumatic key-pressing machines with adjustable strike force. Good source for the actuation-force engineering.
- **Hugging Face LeRobot + SO-101 arm** — the open imitation-learning path (teleoperate → record dataset → train ACT). This is how you get to a *learned* typist instead of a scripted one.
- **Computer-use agents** (Anthropic Computer Use, ChatGPT Agent, Mariner) — the ready-made brain. As of March 2026 Anthropic's Claude Cowork even drives a real Mac's mouse/keyboard, and NVIDIA is loudly declaring the "keyboard-and-mouse era" over — all of which is *software* actuation you'll physicalize.

---

## 6. The Brain — three tiers, in order of when to adopt them

### 6a. Deterministic (your M0 and M2)
For the jiggler and for typing a *known* password, you don't need AI at all. A fixed script says "every 45 s, nudge cursor 20 px and back" or "type this string, press Enter." No perception required (open-loop) or a single template-match to confirm the login field is focused (closed-loop). Start here.

### 6b. Computer-use agent as a drop-in brain (the key insight)
A computer-use agent already emits exactly the action vocabulary you need: `mouse_move(x,y)`, `left_click`, `type("...")`, `key("Enter")`, `scroll`. So you don't build a brain — you build an **action adapter**:

```
agent action  →  adapter  →  motion command
click(x,y)     →           →  gantry.move_to(homography(x,y)); zpoker.tap()
type("pass")   →           →  for ch in "pass": gantry.move_to(key_xy[ch]); zpoker.tap()
```

Feed the agent a screenshot (from the capture card or a rectified camera frame), let it decide, intercept its tool calls, and route them to your hardware instead of the OS. The agent thinks it's clicking pixels; your adapter makes atoms move. This is the fastest route to a *general* operator and it reuses all the reasoning work Anthropic/OpenAI already did.

Caveat: these agents are still weak on multi-step desktop workflows (OSWorld-class success rates are modest and they burn 5–50× the time of a human). For your bounded tasks (log in, launch app, navigate a known HMI) that's fine.

### 6c. VLA / imitation learning (the research path)
When you want the robot to learn dexterous, contact-rich actuation end-to-end rather than via scripted coordinates:

- **Start with ACT** (Action Chunking Transformer) via LeRobot. Teleoperate the arm through ~50 typing demos, record the LeRobotDataset (Parquet + MP4), train. A ~52 M-param ACT policy trains in roughly 4 hours on a 12 GB GPU — a laptop-class RTX 4070, or a slice of the RTX 4500, handles this easily.
- **Then a foundation VLA** if you want language conditioning ("log into the VPN"): **SmolVLA** (450 M, tightest LeRobot integration, runs on modest hardware), **OpenVLA** (7 B, best open language grounding; use the OFT fine-tuning recipe for 25–50× faster inference), or **π0 / π0.5** (flow-matching, smoothest contact-rich motion) and **GR00T N1.5** (NVIDIA, humanoid-oriented, trains in Isaac Sim).
- The 2026 consensus pattern: **foundation VLA as the language-to-task front end + a narrow IL policy (ACT/Diffusion Policy) as the precise action head.** Don't try to make one model do both.

---

## 7. The Hand — actuation choices

### Motion + poke (the recommended MVP path)
A **Cartesian/CoreXY gantry carrying a single Z-poker** beats a fancy hand for typing. It's cheap, rigid, sub-millimeter repeatable, and trivially calibrated. Options ranked for v1:

1. **Repurposed 3D printer or pen-plotter** (CoreXY/Cartesian) with the hotend swapped for a solenoid finger — you likely have a printer already. Klipper/Marlin/GRBL firmware.
2. **Buy a Tapster** — delta motion, camera, GRBL, done. Fastest path to a working rig.
3. **SO-101 arm** (~$130 printed) — more humanlike, also handles the mouse, and unlocks the LeRobot/VLA path. Slightly harder to make typing-precise.

### The finger (Z-axis)
- **Keyboard:** a small **push-pull solenoid** or a servo-driven plunger. Laptop chiclet keys need ~50–60 g actuation force and ~1–2 mm travel — under-press misses, over-press damages or double-triggers. Add a **compliant/spring tip** so you're force-limited by geometry, not by perfect Z calibration.
- **Cursor:** strongly prefer actuating the **trackpad over the mouse.** A trackpad is a *bounded 2D surface* — a single capacitive fingertip gives you clean relative (or absolute, on many pads) positioning and tap-to-click. A physical mouse is unbounded, drifts off its pad, and needs re-centering logic. Use a **conductive/capacitive tip** (conductive silicone or a grounded metal stylus) so the pad registers touch. If you must use a real mouse, put it on a second gantry finger or lift-and-reposition it.

### Solenoid array (rejected for your goal)
One solenoid per key needs no motion but ~60–100 solenoids and a custom jig per keyboard layout — it violates "ANY standard laptop." Fine for a fixed test rig, wrong for a general operator.

### Dexterous hand (the "12 fingers" flex — v3)
If you want to honor the original vision: **LEAP Hand v2** is an 8-DOF, 3D-printed, hybrid rigid-soft hand for ~$200 in parts (v1 was $200 0... i.e. $2,000; v2 dropped it an order of magnitude), with open teleoperation and human-video-retargeting software. Mount it on an arm and you have a genuine dexterous-manipulation research platform. It's overkill for typing, but it's the right toy for "can a VLA learn to touch-type like a human," which is a legitimately interesting question.

---

## 8. Seeing the screen — three strategies

| Strategy | How | Faithful to "no install"? | Difficulty |
|---|---|---|---|
| **Pure camera** | Second camera (or wide overhead) reads the laptop screen; VLM/OCR parses state | 100% — pure atoms in, atoms out | Hard (glare, angle, refresh, resolution) |
| **Capture card** (recommended hybrid) | Laptop's HDMI/USB-C video out → capture dongle → pixel-perfect screenshots to the brain | Yes — a display output installs *nothing* on the target | Easy |
| **Both** | Overhead cam for hand/key registration + capture card for screen state | Yes | Easy–medium |

The capture-card hybrid is the pragmatic sweet spot and still honors your constraint: reading a video-out port is passive and installs no software on the target. Use the overhead camera for **hand-eye/keyboard registration**, and the capture card for **screen-state reading** by the agent. Keep pure-camera screen reading as the "purity mode" for machines with no accessible video out.

---

## 9. Calibration & the genuinely hard problems

This is where the engineering lives. The coordinate-frame chain you must nail:

```mermaid
flowchart LR
    A["Screen pixel<br/>(agent says click here)"] --> B["Camera image plane"]
    B -->|"homography H<br/>(4+ known points)"| C["Workspace plane<br/>(mm on the desk)"]
    C -->|"hand-eye calib"| D["Actuator frame<br/>(gantry/arm coords)"]
    D --> E["Z-poke<br/>(force-limited touch)"]

    K["Keyboard model<br/>key → (x,y) grid,<br/>pitch + row stagger"] --> C
    M["Fiducials<br/>ArUco / AprilTag / STag"] --> B
```

The specific problems, with the numbers that matter:

- **Camera→surface homography.** The workspace is planar, so a single homography maps camera pixels to desk millimeters. Estimate it from ≥4 known points — drop **ArUco/AprilTag** markers at the keyboard corners (Mercury X1 used STag; same idea). Re-estimate whenever the laptop moves.
- **Keyboard geometry model.** Build a `key → (x,y)` dictionary. Key pitch is ~**18–19 mm**; rows are **staggered** (each row shifted horizontally), so encode a per-row offset from a home-row origin. Laptop keys are chiclet (~14 mm caps, tighter pitch, low travel) — your position tolerance is roughly **< 5 mm**, which any gantry hits easily and an arm hits with decent calibration.
- **Hand-eye calibration.** Map the camera frame to the actuator frame once (touch N known points, solve the transform). Standard OpenCV territory.
- **Z-height & force.** The hardest reliability knob. Use a **compliant tip + current/force-limited solenoid** so contact is geometry-bounded. Calibrate touch-down Z per surface (keyboard vs trackpad sit at different heights).
- **Repeatability budget.** Write it down explicitly: `key cap width (~14mm) > position error (camera + homography + mechanical)`. If your total error stack stays under ~5 mm you'll type reliably. Measure each contributor.
- **Closed-loop verification.** After each keystroke, read the screen (capture card) and confirm the character appeared; on mismatch, backspace and retry. This turns an 98%-per-key open-loop typist into a ~100% closed-loop one — essential for passwords where one wrong char fails silently.

---

## 10. The milestone ladder

```mermaid
flowchart LR
    M0["M0 · Jiggler<br/>1 servo/gantry nudges<br/>trackpad every N sec<br/>— no vision"] --> M1
    M1["M1 · Vision pointing<br/>camera + homography;<br/>click a known on-screen<br/>target, verify"] --> M2
    M2["M2 · Password typist<br/>keyboard grid; type fixed<br/>string + Enter at login"] --> M3
    M3["M3 · Closed-loop typing<br/>read screen, detect &<br/>correct wrong chars"] --> M4
    M4["M4 · Agentic nav<br/>Claude Computer Use /<br/>VLA decides; adapter<br/>routes to hardware"] --> M5
    M5["M5 · Generalize<br/>auto-detect layout +<br/>auto-calibrate on any<br/>laptop"]
```

M0 and M2 are exactly the two starters you named. Ship M0 this weekend; it's the "hello world" that proves actuation and gives you an immediately useful artifact (an undetectable keep-alive).

---

## 11. Getting-started kit

### 11a. Hardware tiers

| Tier | What | Buys you | Rough cost |
|---|---|---|---|
| **T0 — Weekend jiggler** | ESP32/Arduino + 1 hobby servo (or micro 2-axis stage) + capacitive stylus tip | M0, actuation proof | ~$25–60 |
| **T1 — Real MVP** | CoreXY/Cartesian stage (repurposed 3D printer **or** Tapster) + solenoid Z-poker w/ compliant capacitive tip + fixed overhead USB cam + HDMI/USB capture dongle | M1–M4 (gantry route) | ~$150–600 (or ~printer you own) |
| **T2 — Arm / learning** | SO-101 (1 or 2 for bimanual) + LeRobot stack + wrist cam | M2–M5 + imitation-learning/VLA path | ~$130–450 per arm |
| **T3 — Dexterous flex** | LEAP Hand v2 on an arm | "12 fingers," VLA dexterity research | ~$200–500 (parts) |

### 11b. Software stack

- **Motion firmware:** GRBL or Klipper/Marlin (gantry); LeRobot + Feetech/Dynamixel drivers (SO-101/arm); Johnny-Five/Arduino (Tapster-style).
- **Vision:** OpenCV for homography + ArUco/AprilTag; **YOLO** (familiar turf) for on-screen UI-element detection; a VLM or OCR (Tesseract/PaddleOCR, or a local VLM on the GPU host) for screen-state reading and closed-loop verification.
- **Brain:**
  - Deterministic scripts (M0/M2).
  - **Anthropic Computer Use loop** with a custom action adapter (M4) — screenshot in, tool-call out, route to hardware.
  - **LeRobot** → ACT (M-series learned typist) → SmolVLA/OpenVLA-OFT/π0 (language-conditioned).
- **Glue:** a small Python service exposing `move_to(x,y)`, `tap()`, `type(str)`, `read_screen()` over the LAN so the brain (anywhere on the network) drives the hand (on the bench).

### 11c. Compute — already over-provisioned

The existing fleet is ideal. **ACT** trains in ~4 h on 12 GB — a laptop-class RTX 4070 is enough. **OpenVLA fine-tune** and larger VLAs want the **RTX 4500 Blackwell** on the GPU host, whose NVFP4 tensor cores will also serve a local VLM for screen parsing. For **on-robot** inference untethered from a laptop, a **Jetson Orin Nano/NX** (~$250–500) runs the full LeRobot inference stack, and the SO-101 was explicitly designed to pair with Jetson.

### 11d. Suggested first purchase

If you want the shortest path to a *working, general* rig: a **Tapster** (motion + camera + CV solved) as the hand, a **capture dongle** for screen reading, and the **Claude Computer Use adapter** as the brain. If you'd rather build and want the learning path open, start with **one SO-101 + a Jetson** and the **LeRobot** tutorial.

---

## 12. Two concrete first recipes

### Recipe A — M0 physical jiggler (this weekend)

1. Mount an ESP32 with one servo so a capacitive tip rests just above the **trackpad** corner.
2. Firmware: every 30–60 s (jittered, so it's not periodic), sweep the servo ~15° and back — a tiny circular drag on the pad. Optionally tap once.
3. That's it. No camera, no calibration. You now have a keep-alive nothing in software can see or block. Success criterion: screen never sleeps, cursor micro-moves.
4. *Upgrade hook:* replace the servo with the T1 gantry later; the jiggler becomes `move_to()` + `tap()` primitives you'll reuse for everything else.

### Recipe B — M2 password typist

1. Fix the laptop position; drop ArUco markers at the keyboard's four corners.
2. Calibrate: capture one overhead frame, compute the camera→desk homography from the markers.
3. Build the key grid: measure home-row origin, set pitch ≈ 18–19 mm, encode per-row stagger offsets → `key_xy[ch]`.
4. Calibrate touch-down Z on the keyboard plane; set solenoid force via a compliant tip.
5. Open-loop test: type a known string into a text field, eyeball errors.
6. Add closed-loop: capture-card screenshot → OCR the field → diff vs intended → backspace/retry on mismatch.
7. Wire the login case: detect the password field is focused (template match), type the secret from a local secret store, press Enter, confirm the desktop/next screen appears.

*Security note:* keep the password in a proper secret store on your controller, not in source; and remember the point of doing this physically is that the secret never enters the target's software stack.

---

## 13. References & starting links

**Prior art / reference designs**
- Tapster Robotics (delta + camera + CV, GRBL; open-source Tapster 2, BSD): https://tapster.io/
- Elephant Robotics — Mercury X1 automated typing (STag + OpenCV): https://www.hackster.io/Elephant-Robotics-Official/automated-typing-mercury-robot-x1-s-precision-and-efficiency-91ad4c
- MyPalletizer poetry-typing robot (virtual key grid, pitch/stagger math): https://www.hackster.io/Elephant-Robotics-Official/i-built-a-robot-arm-that-types-poetry-automatically-ee7053

**Low-cost arms / hands / learning stack**
- Hugging Face LeRobot (library, datasets, policies): https://github.com/huggingface/lerobot
- SO-101 build + calibrate docs: https://huggingface.co/docs/lerobot/so101
- LEAP Hand (v1 site): https://leap-hand.github.io/ · LEAP Hand v2 (~$200, 8-DOF): https://v2.leaphand.com/

**VLA models**
- OpenVLA (7B, OFT fine-tuning recipe): https://github.com/openvla/openvla
- VLA landscape overview (Octo, OpenVLA, π0, GR00T, SmolVLA): https://en.wikipedia.org/wiki/Vision-language-action_model

**Computer-use agents (the reusable brain)**
- Anthropic Computer Use / Claude Cowork desktop control — Anthropic docs + reference implementation.
- Landscape/benchmarks (OSWorld, current state): https://zylos.ai/research/2026-02-08-computer-use-gui-agents/

---

*Build order, one line: **jiggler → vision-registered click → scripted password → closed-loop typing → agent-driven navigation → generalize.** Dumb hand, dumb brain, closed loop first; intelligence and dexterity last.*
