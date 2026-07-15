# Digit

**A robot that operates an ordinary laptop from the outside — a camera reads the
screen, a hand types on the keyboard, and nothing is installed on the target.**

No capture card. No USB. No video tap. No electrical contact of any kind.
Photons in, fingers out.

> **Status: pre-build.** This repository is currently documents — a spec, an
> architecture, and the decisions behind them. No hardware has been assembled and
> no code has been written yet. It's published early because the reasoning is the
> interesting part, and because a build log that starts *after* the decisions is
> a build log with the good bits missing.

---

## Why build this at all?

If you can install software on a machine, **don't build a robot** — a
computer-use agent is roughly 100× cheaper and more reliable, and that problem is
already solved. Physical actuation only earns its place where the software path
is closed.

The clarifying example is **a light switch in a historic home**. It can't be
replaced without damaging the home. The constraint isn't budget and it isn't
politics — it's the building. If you want modern automation on that switch,
there's exactly one path: meet it where a human meets it, at the physical
control.

That switch has cousins everywhere: a valve with nowhere to mount an actuator, a
console whose vendor dissolved a decade ago, a pre-boot login screen where no
operating system exists yet to host an agent, a panel a compliance boundary
forbids you to touch. In every case the *decision* problem is solved — modern AI
knows what to do — and the **reach** problem is not.

These are **middle-to-end** problems. The gap isn't the last mile to the user;
it's the gap between a modern brain and a legacy system's physical controls.

**Typing is the first rung** — not because typing matters most, but because a
screen grades the robot's homework character by character. A switch just gives
you a brighter room. The underlying loop is identical either way: position a
fingertip within ±5 mm, actuate cleanly, verify visually, retry on failure.

## What it is, physically

| | |
|---|---|
| **Arm** | SO-101, 5 DOF, ~$500 |
| **Hand** | [Amazing Hand](https://github.com/pollen-robotics/AmazingHand) — 8 DOF across 4 fingers, $89, no tendons |
| **Eyes** | 3 cameras. The screen camera is 4K with a **rotatable linear polarizer** |
| **Brains** | A quiet bench box for the 30 Hz servo loop, an SBC for the screen, a GPU host for the policy |
| **Total** | ~$800–900 |

## The two ideas worth stealing

**1. Read the screen with a polarizer.** LCD panels emit linearly polarized light
by construction — the polarizer is the last layer of the panel stack. Ambient
glare off the cover glass isn't polarized the same way. A rotatable linear
polarizer on the lens passes the screen's own emission and rejects room
reflections. The resolution math is marginal and that's the point: 4K gives
~340 px/in across a 13" screen, lens MTF eats 30–40% of it, leaving ~22 px on
10 pt text — right at the OCR floor. **4K is the requirement, not a luxury.**

**2. Quantize the hand's poses.** Typing uses about ten discrete hand shapes
(`home`, `index`, `chord_shift`, `salute`, …). Author them once as static servo
targets and the action space collapses from 13-D continuous — 500–2,000
demonstrations — to gripper-class: **50–200**. You keep real fingers, real
chording, real anthropomorphic contact, at gripper-class data cost. It's
reversible: un-quantize later for dexterity research on the same hardware.

Neither of these is published anywhere in a form you can follow. That's why this
repo exists.

## The honest risks

- **Payload.** The hand weighs 400 g. The arm is rated for 400 g. That is zero
  margin, and simulation can only give a lower bound — it models rigid bodies,
  not printed-part flex. Gate M3 measures it on real hardware and gets the
  deciding vote.
- **The screen might be unreadable.** Gate M4.1 turns "can a camera read a
  screen?" into a number, for ~$100, before the arm even ships.
- **Capacitive touch is unproven.** The hand's TPU fingertips may not register on
  a trackpad at all. TPU isn't conductive. Requirement R1 depends on this, and
  it's not yet answered.

## Read in this order

| Document | What's in it |
|---|---|
| **[docs/SPEC.md](docs/SPEC.md)** | The specification. Requirements, architecture, every design decision and its reasoning, the risk register, and what's been ruled out. **Start here.** |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Every decision and its *why*, as a running table |
| [docs/primer.md](docs/primer.md) | Background: why physical, prior art, the full option space |
| [docs/build-guide.md](docs/build-guide.md) | The build: BOM, `DigitRobot` sketch, phases, the air-gap eye |
| [docs/project-plan.md](docs/project-plan.md) | Milestones, gates, schedule, Week 0 checklist |
| [docs/adr-001-device-separation.md](docs/adr-001-device-separation.md) | Why three machines instead of one |
| [docs/design-review.md](docs/design-review.md) | The layer stack, the ROS decision, the simulation approach |

Some of the companion documents predate decisions recorded in the spec and are
kept as written — they're the reasoning trail, not the current truth. **Where a
companion document and `SPEC.md` disagree, the spec wins**, and the conflict is
recorded rather than quietly averaged.

## The name

From Adrian Tchaikovsky's [*Service Model*](https://en.wikipedia.org/wiki/Service_Model)
(2024), in which a robot valet goes looking for a reason to exist and picks up a
companion called the Wonk.

<details>
<summary><b>Why the Wonk specifically</b> — mild spoiler for the novel</summary>

<br>

The Wonk is a **Mechanical Turk**: a human passing as a machine.

Which is exactly how this project starts. The hand poses are authored by a human
placing the fingers and writing down where they landed. The demonstrations are a
human driving a leader arm while the robot copies. The scripted typist is a
human's script. **Every rung up to M8 is a person doing the robot's job while the
robot watches** — that's not a shortcut, that's what imitation learning *is*.

The robot earns its way out of the Turk. It doesn't start there.

</details>

## Standing on

[LeRobot](https://github.com/huggingface/lerobot) ·
[SO-101](https://huggingface.co/docs/lerobot/so101) ·
[Amazing Hand](https://github.com/pollen-robotics/AmazingHand) (Pollen Robotics) ·
[pytransform3d](https://github.com/dfki-ric/pytransform3d) ·
MuJoCo + Mink · PaddleOCR

Prior art that deserves the credit:
[Tapster](https://tapster.io/) (Jason Huggins) is the closest existing thing and
would be the fast path to a working robot. This is deliberately the slow path —
it's a learning project first.

## License

[Apache 2.0](LICENSE) — © 2026 Scott Francis.
