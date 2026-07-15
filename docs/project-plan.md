# Project "Digit" — Project Plan

**Objective:** An air-gapped robot that sits in front of any standard laptop, reads its screen through a camera, and operates its keyboard and trackpad with an anthropomorphic hand.

**Stack:** SO-101 (assembled) + Amazing Hand ($89) + 3 cameras + EliteDesk 800 G2 DM bench controller + the GPU host for training.
**Budget:** ~$800–900. **Effort:** ~110 focused hours. **Calendar:** ~18–20 weeks at a realistic consultant's pace.

---

## 1. Fleet assignment

| Machine | Role | Notes |
|---|---|---|
| **EliteDesk 800 G2 DM #1** | **Bench controller** — Ubuntu 24.04, 2× USB serial (arm + hand), 3 cameras, LeRobot record/execute @30Hz | 24.04 ships Python 3.12 = LeRobot's floor |
| **EliteDesk 800 G2 DM #2** | **Cold spare + staging box** | Identical hardware = swap in minutes. Test OS/driver changes here so you never break the working bench. |
| **GPU host** (RTX 4500, 32 GB) | Training, VLM screen reader, **async inference** | Over the LAN |
| **OrangePi 5 Plus** (RK3588) | **v2 appliance target + RKNN vision node** | Not v1. See §7. |
| Laptop / desktop workstations | Nothing required | Optional dataset viz / backup training |

### The Desktop Mini constraint, and why it doesn't hurt

**No PCIe slot. No GPU. Ever.** That kills the "add a low-profile A2000 later" escape hatch I'd held open for the SFF.

It doesn't matter, because **ACT predicts a chunk of ~50 future actions per forward pass.** At 30fps that's one inference every ~1.7 seconds — not 30 per second. LAN RTT is noise at that timescale, and LeRobot supports remote GPU servers for async inference explicitly. The DM drives hardware; the GPU host runs the policy.

**Two DM-specific things to engineer around:**

1. **USB bandwidth.** Skylake's PCH shares one USB 3.0 controller across all ports (~5 Gbps). Raw YUY2 4K@30 alone is ~4 Gbps — it will saturate. **Force MJPEG on every camera.**
2. **Throttle CAM-2 to 1–2 fps.** The screen reader is a *semantic* loop, not a visuomotor one. It doesn't need 30fps and shouldn't have it. This single decision makes the bandwidth question disappear.

Port count is tight (2 serial + 3 cameras + your own KB/mouse). The powered USB 3.0 hub in the BOM isn't optional.

---

## 2. The critical-path insight: order the adapter in Week 0

**The SO-101 wrist STLs and the Amazing Hand CAD are both open source and downloadable right now.** The adapter is not blocked on physical parts arriving.

```mermaid
flowchart LR
    A["Week 0:<br/>download both CADs"] --> B["Design adapter<br/>(flat plate, 2 bolt circles)"]
    B --> C["Order from JLC3DP<br/>~$30, ~2 weeks"]
    C --> D["Arrives WITH the arm<br/>not 3 weeks after"]
    E["Naive path:<br/>wait for parts →<br/>measure → design →<br/>order → wait 2 more weeks"] -.->|"3 weeks lost"| D
```

**Design and order it in Week 0.** Verify with calipers when the real parts land; budget one re-spin ($30, 2 weeks) in the plan. Two iterations is the realistic expectation, and it costs $60 and zero weekends.

**Check the community first** — the AmazingHand GitHub and the LeRobot Discord `#so-arm` channel. Both projects live in the Hugging Face orbit (Pollen was acquired by HF). Someone may have already posted this.

---

## 3. Milestones

| ID | Milestone | Exit criteria (the gate) | Effort | Depends |
|---|---|---|---|---|
| **M0** | Procure & prep | All orders placed **incl. adapter v1**; Ubuntu 24.04 + LeRobot on DM#1; `lerobot-find-port` runs | 4h | — |
| **M1** | Arm bring-up | Leader→follower mirrors smoothly; 10-min run with no overheat; calibration saved under a permanent `--robot.id` | 6h | M0 |
| **M2** | Hand solo | 10 named poses commanded on its **own isolated bus**; load + temp telemetry logging to disk | 8h | M0 |
| **M3** ⭐ | **Marriage + sag test** | Hand mounted; `DigitRobot` v1 accepts (5 joints + pose name); **sag measured at 3 reaches** | 10h | M1, M2, adapter |
| **M4** ⭐ | **Screen reader** | Read a login prompt + a text field under **3 lighting conditions** at ≥95% char accuracy | 16h | M0 *(parallel)* |
| **M5** | Error budget | 50-point error map documented; systematic vs. random classified; **laptop repositioned into the good zone** | 8h | M3 |
| **M6** | Visual servoing | Land on a commanded key center within tolerance, **20/20** | 12h | M5, M4 |
| **M7** | Scripted typist | 16-char password typed correctly **10/10**; one real chord (Shift+key) works | 12h | M6 |
| **M8** | ACT | 50–200 demos recorded; trained policy matches scripted performance | 20h | M7 |
| **M9** | Agent brain | "Log into X" end-to-end via computer-use adapter | 12h | M8, M4 |
| **M10** | Appliance (v2) | OPi5+ RKNN node; untethered operation | — | M9 |

**~110 hours to M9.** At a realistic 6h/week that's ~18 weeks. At 10h/week, ~11 weeks. Be honest with yourself about which one you are — the plan doesn't care, but your expectations should.

---

## 4. Schedule

```mermaid
gantt
    title Project Digit — three parallel tracks
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Procurement
    Order arm / hand / cameras      :done, p1, 2026-07-15, 3d
    Design + order adapter v1       :crit, p2, 2026-07-15, 5d
    Ubuntu 24.04 + LeRobot on DM1   :p3, 2026-07-16, 3d
    Hardware in transit             :p4, after p1, 18d
    Adapter re-spin (budgeted)      :p5, 2026-08-17, 14d

    section A · Mechanical
    M1 Arm bring-up                 :a1, after p4, 7d
    M2 Hand solo + pose authoring   :a2, after p4, 10d
    M3 Marriage + SAG GATE          :crit, a3, after a2, 10d
    M5 Error budget                 :a4, after a3, 7d
    M6 Visual servoing              :a5, after a4, 14d
    M7 Scripted typist              :a6, after a5, 14d

    section B · Perception (parallel)
    M4 Screen reader + polarizer    :crit, b1, 2026-07-20, 28d
    B slack / ROI fallback          :b2, after b1, 10d

    section C · Learning
    M8 ACT demos + train            :c1, after a6, 21d
    M9 Agent brain                  :c2, after c1, 14d
```

**The whole point of this chart is Track B.** M4 (screen reader) depends on *nothing but a camera and a laptop*. It is simultaneously your **riskiest unknown** and **completely independent of the arm**. Start it the day the camera arrives, while the arm is still in a box. If it's going to fail, you want to know in August, not November.

---

## 5. Gates & pivot criteria

Decide these **now**, in cold blood, before you're emotionally invested in a robot on your bench.

### Gate M3 — the sag test ⭐

400g hand on a 400g-rated arm. This is where physics votes.

```mermaid
flowchart TB
    G["M3: measure sag at 3 reaches<br/>with hand mounted"] --> D{"Sag at working reach?"}
    D -->|"< 3mm"| P1["PROCEED as planned"]
    D -->|"3-8mm"| P2["MITIGATE:<br/>• move laptop closer to base<br/>• thin the adapter<br/>• remove gripper assembly<br/>• 12V follower servos<br/>→ then re-measure"]
    D -->|"> 8mm, unrecoverable"| P3["PIVOT:<br/>bigger arm (~$2.5-3k)<br/>hand + everything else transfers<br/>sunk cost = $89"]
    P2 --> D
```

**The pivot is cheap and that's the point.** If the arm can't hold the hand, you lose $500 and keep the hand, the cameras, the screen reader, the DigitRobot code, and everything you learned. Don't let a $500 arm hold a project hostage.

### Gate M4 — the screen reader

| Result | Action |
|---|---|
| ≥95% char accuracy, 3 lighting conditions | Proceed |
| Readable but marginal | **ROI cropping** — a 4K sensor cropped to a text-field region has plenty of pixels. This is the fallback, and it needs **no new hardware**. |
| Unreadable | Better optics before better cameras: macro/prime lens, kill overhead lights, re-dial the polarizer. **The air gap is not negotiable — that's the project's reason to exist.** |

### Gate M8 — pose quantization held?

If ACT needs >200 demos with quantized poses, the quantization isn't buying what it should. Re-examine the pose set before adding data. Ten poses should cover typing; if it doesn't, you probably need *different* poses, not *more* demonstrations.

---

## 6. Risk register

| Risk | P | Impact | Trigger to watch | Response |
|---|---|---|---|---|
| **Payload sag** | High | High | M3 measurement | §5 gate. Hand transfers. |
| **Screen unreadable** | Med | High | M4, week ~5 | ROI crop → optics → lighting |
| Adapter fit wrong | Med | Low | Calipers on arrival | Re-spin budgeted ($30, 2wk) |
| Accuracy worse than ±4mm | Med | Med | M5 error map | Visual servoing (M6) is already the plan |
| USB bandwidth | Low | Med | Dropped frames at M3 | MJPEG + throttle CAM-2 + powered hub |
| **Encoding slow on Skylake** | Med | Low | Long waits after episodes | Batch encoding; it's async, so it costs patience not data |
| STS3215 overheat | Low | Low | Long record sessions | 5-min rests per ~100 episodes |
| Two identical webcams | Low | Med | Recorder crashes ~every 5 episodes | **Buy 3 different models** |
| Scope creep into OPi5+ | **Med** | Med | You, in October, "just porting the vision to RKNN" | §7. It's v2. Write it down and move on. |

---

## 7. The OrangePi 5 Plus — deliberately deferred, and why it's the best part of v2

**Keep it off the critical path.** ARM64 + PyTorch + LeRobot is more friction than x86, and the DM is free and already correct.

But it's the right **v2** target, for a reason that's specific to you:

```mermaid
flowchart LR
    V1["v1: prototype on x86<br/>EliteDesk DM + the GPU host<br/>tethered, bench-bound"] --> V2
    V2["v2: deploy on RK3588<br/>OrangePi 5 Plus<br/>NPU-accelerated key detection<br/>appliance-sized, 12V"]
    V2 --> USE["The actual use case:<br/>wheel it up to a locked<br/>OT console in a refinery"]
```

The project's whole premise — "put it in front of ANY standard laptop" — implies a thing you can *carry to the laptop*. An OPi5+ is appliance-sized; a DM plus power brick is luggage.

And the RK3588's 6-TOPS NPU running YOLO for key/UI detection via RKNN is **precisely the shape of prior embedded NPU computer-vision work.** Prototype on x86, deploy on Rockchip — that's the same arc, and it means v2 costs a fraction of what it'd cost anyone else.

**That's exactly why it's a trap right now.** It's the most familiar, most comfortable work in the project, which makes it the most tempting thing to do instead of the hard, unfamiliar work (sag, screen reading, sim2real). Write "M10" on a card, put it in a drawer, and don't open the drawer until M9 passes.

---

## 8. Week 0 checklist

**Tonight (free, unblocks everything):**
- [ ] Ubuntu 24.04 → EliteDesk DM #1. Confirm `python3 --version` says 3.12.
- [ ] `pip install "lerobot[all]"` — verify it resolves before any hardware exists
- [ ] the LAN on DM #1; confirm the GPU host reachable
- [ ] Download SO-101 STLs + AmazingHand CAD
- [ ] Search AmazingHand GitHub issues + LeRobot Discord `#so-arm` for an existing adapter

**This week (money):**
- [ ] **SO-101 assembled pair, 12V follower** — longest lead, order first
- [ ] **Amazing Hand, $89** — Seeed. **Handedness = your dominant hand.**
- [ ] 4K USB camera **with MJPEG support** + **rotatable linear polarizer**
- [ ] 2× *different-model* USB cameras
- [ ] 3× articulating camera arms, 4× bar clamps, powered USB 3.0 hub
- [ ] **Adapter v1 → JLC3DP** (don't wait for parts)

**Week 1–2 (while hardware ships):**
- [ ] Start **M4**. Camera + polarizer + a laptop is all you need. This is the risky one — buy down the risk while you're blocked on shipping anyway.
- [ ] Draft the `DigitRobot` skeleton against the LeRobot `Robot` interface
- [ ] Write the sag-test procedure *before* you have a robot to test — you'll be more honest about the pass criteria now than you will be with the thing assembled in front of you

---

## 9. Definition of done

**M9 / v1 complete:** The robot sits in front of a laptop it has never touched, with no electrical connection of any kind. You say "log into the VPN." A camera reads the screen. An arm and an eight-fingered hand type the password, hit Enter, and confirm the desktop appeared — correcting its own typos along the way.

**Blog post, and it writes itself.** Two pieces in it are genuinely unpublished: reading a laptop screen well enough to drive an agent through nothing but photons, and quantizing a dexterous hand's pose space down to gripper-class data cost.

---

*One line: **order the adapter Friday, start the screen reader while the arm ships, and let M3 vote on the payload.** The OrangePi stays in the drawer until M9.*
