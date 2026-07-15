# Project "Digit" — Startup Guide v2
### An air-gapped, vision-only, arm+hand robot that operates a laptop

**Stack decided:** SO-101 (assembled) + Amazing Hand ($89) + 3 cameras + EliteDesk 800 G2 bench controller + the GPU host for training.
**Budget:** ~$750–850. **Craftsmanship:** kit assembly only. **Fabrication:** zero.

---

## 0. The stack

| Subsystem | Choice | Why |
|---|---|---|
| **Arm** | SO-101, assembled, 12V follower | ~$500, LeRobot-native, USB serial (no CAN tax) |
| **Hand** | **Amazing Hand** (Pollen Robotics) | **$89**, 8-DOF, kit w/ printed parts, no tendons, Feetech bus |
| **Eyes** | 3× cameras + rotatable linear polarizer | Air-gap compliant; polarizer is the key trick |
| **Bench controller** | **HP EliteDesk 800 G2** + Ubuntu 24.04 | Free, and 24.04 ships Python 3.12 = LeRobot's floor |
| **Training / VLM** | GPU host (RTX 4500, 32 GB) over the LAN | Already yours |
| **Teleop** | SO-101 leader (arm) + MediaPipe webcam (hand) | **No $3,500 glove** |

Total DOF: **5 (arm) + 8 (hand) = 13.**

---

## 1. The design insight that makes this tractable

Everything above is affordable. The thing that was going to kill you is **demonstrations** — a dexterous hand needs ~5× the data, and a 6-DOF hand turns a 300-demo task into 1,200–2,000 demos.

**So don't learn the hand continuously. Quantize it.**

Typing uses a tiny, discrete set of hand poses:

```
POSE_HOME        all fingers curled, resting
POSE_INDEX       index extended  → primary poke
POSE_MIDDLE      middle extended → alternate poke
POSE_PINCH       index+thumb     → trackpad / stylus grip
POSE_CHORD_L     pinky extended + index extended  → Shift+key
POSE_CHORD_CTRL  ring + index    → Ctrl+key
POSE_SALUTE      3 fingers       → Ctrl+Alt+Del
POSE_FLAT        all extended    → trackpad swipe
```

Eight to twelve poses covers essentially all of typing. So the action space collapses:

```mermaid
flowchart LR
    A["Naive:<br/>5 arm DOF continuous<br/>+ 8 hand DOF continuous<br/>= 13-D continuous<br/>→ 500-2000 demos"] --> B
    B["Quantized:<br/>5 arm DOF continuous<br/>+ 1 categorical (10 poses)<br/>≈ gripper-class action space<br/>→ 50-200 demos"]
```

**You get the hand — real fingers, real chording, real anthropomorphic contact — at gripper-class data cost.** The 8 DOF are still there; you're just not asking a neural net to rediscover that "index extended" is a useful configuration. You hand-author the poses once (they're static servo targets, trivially teleoperated and saved), and the policy learns *when* to use them and *where* to put the wrist.

And it's reversible: when you want the dexterity research later, un-quantize and let the policy control all 8 DOF continuously. The hardware doesn't change. **This is the single most important decision in the project — it's what makes a hand affordable in demonstrations, not just dollars.**

It also solves an ergonomic problem you'd otherwise hit hard: you can't drive a leader arm with one hand *and* gesture at a MediaPipe camera with the other, because the robot hand is handed (left or right) and you'd be mirroring. With quantized poses, **you author poses once, then teleoperate only the arm.** One hand on the leader. Done.

---

## 2. Architecture

```mermaid
flowchart TB
    subgraph TARGET["TARGET LAPTOP — zero electrical contact"]
        SCR["Screen"]
        KB["Keyboard"]
        TP["Trackpad"]
    end

    subgraph BENCH["EliteDesk 800 G2 · Ubuntu 24.04 · bench controller"]
        LR["LeRobot<br/>record / execute @30Hz"]
        DR["DigitRobot class<br/>composes arm + hand"]
    end

    subgraph HW["HARDWARE"]
        ARM["SO-101 follower<br/>USB serial · STS3215 bus"]
        HND["Amazing Hand<br/>USB serial · SCS0009 bus"]
        C1["CAM-1 wrist"]
        C2["CAM-2 screen<br/>4K + polarizer"]
        C3["CAM-3 overhead"]
    end

    subgraph REMOTE["GPU host · RTX 4500 · via LAN"]
        TR["ACT / VLA training"]
        VLM["VLM screen reader"]
        SIM["MuJoCo sim (optional)"]
    end

    LR --> DR --> ARM
    DR --> HND
    ARM --> HND
    HND -->|"presses"| KB
    HND -->|"touches"| TP
    KB -.-> SCR
    SCR -->|"photons only"| C2
    KB --> C1
    KB --> C3
    C1 --> LR
    C3 --> LR
    C2 --> VLM
    VLM --> LR
    LR <-->|"the LAN:<br/>datasets up, policies down,<br/>async inference"| TR
```

**Note the two serial buses.** The arm runs STS3215 servos; the hand runs SCS0009 on its own XIAO driver board. Both are Feetech/SCServo, but they're different protocol classes (SMS_STS vs SCSCL). **Keep them on separate USB ports.** Don't try to merge the buses — separation means you can bring up and debug the hand in complete isolation from the arm, which is worth more than one fewer cable.

---

## 3. The EliteDesk — what it can and can't do

**It's a good choice**, and not just because it's free.

| Aspect | Verdict |
|---|---|
| **Python 3.12** | ✅ **Ubuntu 24.04 LTS ships 3.12 natively** — exactly LeRobot's minimum. No pyenv gymnastics. |
| **Skylake support** | ✅ 6th-gen Intel is boringly well-supported on 24.04 |
| **USB serial × 2** (arm + hand) | ✅ Trivial |
| **RAM/disk** | ✅ "Decent" is plenty — LeRobot recording is I/O, not RAM |
| **3× USB cameras** | ⚠️ **Watch bandwidth.** Spread them across separate USB root hubs, force **MJPEG** not raw YUV. A 4K stream plus two VGA streams will saturate a single USB 3.0 controller. |
| **Video encoding at record time** | ⚠️ **The real bottleneck.** LeRobot encodes episodes to MP4; modern codecs on a Skylake CPU are slow. Encoding is batched/async after episodes, so it won't drop frames — but expect to wait between recording sessions. Tune `--dataset.video_encoding_batch_size`. |
| **Training** | ❌ No. That's the GPU host's job. |
| **ACT inference @30Hz** | ⚠️ CPU-only 52M-param ACT is marginal. **See below.** |

### Which form factor do you have?

This matters for exactly one reason: **the SFF has a low-profile PCIe x16 slot; the Desktop Mini does not.** If you have SFF units and inference turns out too slow, a low-profile, slot-powered GPU (RTX A2000, T1000) drops right in — no PSU upgrade, no 6-pin. That's your escape hatch. If they're all Desktop Minis, you have no GPU option and you'll want the remote-inference path below. Check before you commit one to the bench.

### Remote inference over the LAN — and why it actually works

You'd think a 30Hz control loop can't tolerate a network hop. **Action chunking means it can.**

ACT predicts a *chunk* of ~50 future actions per forward pass. You execute the chunk open-loop, then re-predict. At 30fps and k=50, that's **one inference every ~1.7 seconds** — not 30 per second. LAN RTT is noise at that timescale. LeRobot supports remote GPU servers for async inference explicitly.

So: **EliteDesk drives the hardware, the GPU host runs the policy.** The chunking that makes ACT work is the same property that makes your existing fleet layout work. Nice when that happens.

Set the EliteDesk up with the LAN, mount the GPU host's model dir or pull checkpoints, done.

---

## 4. BOM

| Item | Qty | Est. | Notes |
|---|---|---|---|
| **SO-101 assembled pair** (leader + follower, 12V follower) | 1 | ~$500 | WowRobo / PartaBot / Waveshare / Hiwonder. **Specify assembled + resin parts if offered.** |
| **Amazing Hand kit** | 1 | **$89** | Seeed Studio. **Pick the handedness now** — see §5. |
| 4K USB camera (CAM-2, screen) | 1 | ~$100 | The one to spend on. MJPEG support required. |
| **Rotatable linear polarizer** for CAM-2 | 1 | ~$30 | Best value-per-dollar in the BOM |
| USB cameras (CAM-1 wrist, CAM-3 overhead) | 2 | ~$60 | **Different models.** See traps. |
| Articulating camera arms / magnetic bases | 3 | ~$60 | **Buy these. Do not fabricate mounts.** |
| Bar clamps | 4 | ~$25 | Everything bolted down |
| Powered USB 3.0 hub (separate controller) | 1 | ~$30 | Camera bandwidth insurance |
| **SO-101 ↔ Amazing Hand wrist adapter** | 1 | ~$20–40 | **Print-on-demand.** See §5. |
| EliteDesk 800 G2 | — | $0 | Already yours |

**~$800–900.**

---

## 5. The two open items

### 5a. The wrist adapter — order it, don't make it

The Amazing Hand's wrist interface targets Reachy2. You need SO-101 wrist → Amazing Hand palm. Pollen: "don't panic if you want to use it on another robot, **CAD files are open source and easily customizable**."

Your path, in order:
1. **Check the community first.** Both projects live in the Hugging Face orbit (Pollen was acquired by HF; SO-101 is LeRobot's flagship). Someone has likely posted this adapter. Check the AmazingHand GitHub issues/discussions and the LeRobot Discord `#so-arm` channel before drawing anything.
2. If not: it's a **flat plate with two bolt circles**. Trivial CAD (or ask me — it's a parametric plate, not an art project).
3. **Send it to JLC3DP / Craftcloud / Shapeways.** ~$20–40, arrives in a week, better tolerance than anything a basic shop produces.

**You order it. You never fabricate it.** That's the rule for this whole project.

> 💡 **Reclaim payload here.** Removing the SO-101's gripper assembly (servo + jaws) frees mass at the very end of the moment arm — the worst possible place for it. Make the adapter as thin and light as the bolt pattern allows. Every gram at the wrist costs you multiples in sag.

### 5b. Handedness — decide before you order

The kit ships as left **or** right. With pose quantization (§1) you're not doing MediaPipe teleop, so mirroring doesn't bite you — but the hand still has an **opposable thumb that opposes the index finger only**. That asymmetry determines which side of the keyboard your pinch/trackpad poses reach comfortably.

**Recommendation: buy the hand matching your own dominant hand**, mount the laptop where a human would sit, and let your own intuition about reachability transfer. If you ever do want MediaPipe teleop later, you'll gesture with the matching hand and no mirroring is needed. Cheap insurance at $89.

---

## 6. The core software task: `DigitRobot`

This is the real work, and it's exactly the system learning you asked for. **Python, not sheet metal.**

Write a LeRobot `Robot` subclass composing two devices into one action/observation space:

```python
class DigitRobot(Robot):
    """SO-101 arm (5 DOF continuous) + Amazing Hand (quantized poses)."""

    HAND_POSES = {              # authored once, saved as servo targets
        "home":       [...],    # 8 SCS0009 positions
        "index":      [...],
        "chord_shift":[...],
        # ...
    }

    def __init__(self, arm_port, hand_port):
        self.arm  = SO101Follower(port=arm_port)     # STS3215 bus
        self.hand = AmazingHand(port=hand_port)      # SCS0009 bus, separate

    @property
    def action_features(self):
        # 5 continuous joint targets + 1 categorical pose index
        ...

    def send_action(self, action):
        self.arm.send_action(action[:5])
        self.hand.set_pose(self.HAND_POSES[action.pose])

    def get_observation(self):
        # arm joints + hand joint feedback + 2 camera frames
        # (CAM-2/screen goes to the VLM, not into the ACT observation)
        ...
```

Three things to get right:

1. **The hand exposes real telemetry** — position, load, *and temperature* per servo, streamed live. Log all of it. Load is a free contact sensor: a spike means you touched a key. That's a genuinely useful signal for closed-loop verification, and it costs you nothing.
2. **CAM-2 is not an ACT observation.** The screen camera feeds the VLM/verifier, on a slow loop. Feeding a 4K screen frame into a 30Hz visuomotor policy is a waste of bandwidth and will hurt the policy. Keep the loops separate: fast visuomotor (wrist + overhead), slow semantic (screen).
3. **Pose authoring is teleop-lite.** Put the hand in a pose by hand (SCS0009s are back-drivable enough at low torque), read the positions, save the dict. No glove, no MediaPipe, twenty minutes.

---

## 7. The air-gap eye (CAM-2)

Unchanged from v1, and still the most novel piece of the project.

**The trick: LCD panels emit linearly polarized light by construction** — the polarizer is literally the last layer of the panel stack. Ambient glare reflecting off the screen's glass is *not* polarized the same way. A rotatable linear polarizer on your lens passes the screen's own emission and attenuates room reflections. Machine-vision practice: polarizers are "second to none in reducing the bright hotspot," with maximum rejection at 90° between polarization axes.

| Issue | Mitigation |
|---|---|
| Resolution (13" 1080p ≈ 166 PPI, must OCR 10pt) | **4K camera** → ~2× oversampling |
| Glare | **Rotatable linear polarizer**, dialed by hand |
| Moiré | 4K oversampling + slight defocus + non-integer distance |
| Refresh banding / PWM backlight | Exposure **longer than 1/30s** — you want more integration, not global shutter |
| Keystone | Mount near-perpendicular, then homography from screen corners |
| Pixels → text | **PaddleOCR** for the fast verify loop, and the GPU host's **resident vision-capable LLM** for occasional semantic reads. Note: the card has no headroom for a *second* resident model alongside the primary — plan on borrowing the resident one, not standing up a dedicated VLM. |

Nobody has published a solid "read a laptop screen through a camera well enough to drive an agent" writeup. **That's your blog post** — and it's the same shape as reading an OT/HMI console you're not permitted to touch.

---

## 8. Phases

```mermaid
flowchart LR
    P1["P1 · Bench<br/>EliteDesk + Ubuntu 24.04<br/>arm teleop works"] --> P2
    P2["P2 · Hand solo<br/>author 10 poses<br/>on its own bus"] --> P3
    P3["P3 · Marry them<br/>adapter + DigitRobot<br/>MEASURE THE SAG"] --> P4
    P4["P4 · CAM-2 screen reader<br/>polarizer + VLM<br/>(riskiest — front-load)"] --> P5
    P5["P5 · Error budget<br/>ArUco grid, 50 points"] --> P6
    P6["P6 · Visual servoing<br/>CAM-1 closes the loop"] --> P7
    P7["P7 · Scripted typist<br/>+ chording + verify/retry"] --> P8
    P8["P8 · ACT<br/>50-200 demos"] --> P9
    P9["P9 · Agent brain"]
```

**P1 — bench**
```bash
# Ubuntu 24.04 on the EliteDesk — Python 3.12 is already there
pip install "lerobot[all]"

lerobot-find-port          # run twice, unplug to identify arm vs hand
lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM0
lerobot-calibrate    --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=digit_follower
lerobot-calibrate    --teleop.type=so101_leader  --teleop.port=/dev/ttyACM1 --teleop.id=digit_leader
lerobot-teleoperate  --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=digit_follower \
                     --teleop.type=so101_leader  --teleop.port=/dev/ttyACM1 --teleop.id=digit_leader
```

**P2 — hand on its own.** Assemble the kit, run Pollen's demo programs, author your pose dictionary. **Do not attach it to the arm yet.** Debug it in isolation — that's the whole point of separate buses.

**P3 — the moment of truth.** Adapter arrives, hand goes on. **Measure the sag immediately**: command a pose at three reaches, compare commanded vs. actual with CAM-3. This is where the 400g-on-400g risk resolves. Result determines everything downstream.

**P5 — error budget.** ArUco grid, 50 known points, actual vs. commanded, build a map, **put the laptop where the arm is good.** Same discipline as characterizing sensor error before engineering around it in OT — you already do this reflexively; here it's just millimeters instead of milliamps.

**P8 — ACT.** With quantized poses you're at ~gripper-class data cost. Start at 50 episodes. Sim (MuJoCo) is still available if you want it, but with quantization you probably don't need it for v1.

---

## 9. Risks, honestly

| Risk | Severity | Mitigation |
|---|---|---|
| **400g hand on 400g-rated arm** | **High** | Keep work close to base; hand *rests on the keyboard* during typing (not a static cantilever); thin adapter; remove gripper. **P3 tells you the truth.** At $89 the hand transfers to a bigger arm. |
| SO-101 accuracy ~±2–4mm repeatability, worse absolute; keycaps are ~14mm on 18–19mm pitch | Medium | Visual servoing (P6) converts accuracy→repeatability. Screen verify + backspace/retry catches the rest. |
| CAM-2 can't read the screen reliably | Medium | Polarizer + 4K + long exposure. **Front-loaded to P4** so you learn early. |
| EliteDesk USB bandwidth / encode speed | Low | MJPEG, separate root hubs, powered hub, batch encoding |
| Adapter doesn't exist / needs iteration | Low | Community first, then print-on-demand; two iterations = ~$60 and two weeks |
| SCS0009 hobby-grade servos wear | Low | They're $2 each and in the kit. Buy spares. |

**The honest headline: the payload margin is zero and I can't engineer that away from here.** But the hand costs $89, the failure is visible in P3, and the fallback (bigger arm later) preserves everything else you built. That's a good risk to take.

---

## 10. Traps

1. **Two identical webcams break `lerobot-record`** — USB paths get reassigned, crashing recording every ~5 episodes. Three *different* models, or pin by serial.
2. **Don't watch the robot while demonstrating.** A builder's ACT policy failed because he glanced at the follower during recording — feeding himself information the cameras never saw. Watch the feed.
3. **Consistent `--robot.id` forever.** Calibration files are keyed on it.
4. **Visualize every dataset before training.** Most LeRobot failures are data/hardware alignment, not the model.
5. **A bumped laptop silently invalidates your homography.** Re-detect fiducials every N actions — or put an IMU on it.
6. **STS3215s overheat on long sessions.** 5-minute rests every ~100 episodes. Thermal drift is accuracy drift.
7. **Don't merge the servo buses.** STS ≠ SCS protocol class. Two ports, two devices, sane debugging.
8. **Clamp everything.** 2mm of bench shift invalidates your entire error map.

---

## 11. Order list

1. **SO-101 assembled pair, 12V follower** — WowRobo / PartaBot / Waveshare *(long lead — order first)*
2. **Amazing Hand, $89, handedness = your dominant hand** — Seeed Studio
3. 4K USB camera w/ MJPEG + **rotatable linear polarizer**
4. 2× different USB cameras
5. 3× articulating camera arms, 4× bar clamps, powered USB 3.0 hub
6. Ubuntu 24.04 ISO → EliteDesk *(free, do it tonight)*

---

## 12. Links

- **Amazing Hand announcement** (design rationale, BOM, ILDA lineage): https://huggingface.co/blog/pollen-robotics/amazing-hand
- **Amazing Hand GitHub** (CAD, firmware, assembly guide, demos): https://github.com/pollen-robotics/AmazingHand
- **Amazing Hand kit, $89**: https://www.seeedstudio.com/Amazing-Hand-Right-Hand-The-Open-Source-Robotic-Hand-Developer-Kit.html
- **Kit contents breakdown**: https://www.cnx-software.com/2025/12/02/amazing-hand-a-8-dof-3d-printable-open-source-robotic-hand-for-prototyping-and-research/
- **SO-101 × LeRobot**: https://huggingface.co/docs/lerobot/so101
- **Imitation learning tutorial**: https://huggingface.co/docs/lerobot/il_robots
- **SO-ARM100/101 upstream** (STLs for the adapter's mating geometry): https://github.com/TheRobotStudio/SO-ARM100
- **Polarizers in machine vision**: https://advancedillumination.com/application-notes/using-polarizing-filters-in-machine-vision/

---

*One line: **quantize the hand, buy the mounts, order the adapter, and let P3 tell you the truth about payload.** Everything else is Python.*
