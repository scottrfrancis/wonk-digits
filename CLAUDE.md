# Project Digit

Digit is a robot that sits in front of an ordinary laptop, reads its screen
through a camera, and types on its keyboard with a small anthropomorphic hand.
It installs nothing on the target machine and makes no electrical contact with
it — photons in, fingers out. The point isn't typing. There's a large installed
base of systems that can't be modernized *physically* — the clarifying example
is a light switch in a historic home that can't be replaced without damaging the
home, and its cousins are everywhere: a valve with nowhere to put an actuator, a
console whose vendor is long gone, a panel a compliance boundary forbids you to
touch. Digit puts current AI on those systems anyway, by meeting them where
humans meet them: at the physical control. We call these **middle-to-end**
problems — the gap isn't the last mile to the user, it's the gap between a
modern brain and a legacy system's physical controls. Typing is the first rung
because a screen grades the robot's homework character by character; a switch
just gives you a brighter room. Two goals, in this order: **learning**
(imitation learning, VLA, visual servoing, sim2real, multi-DOF coordination —
the project is deliberately built rather than bought), then **practical**.

**This repository is public.** Nothing in any tracked file — including this one —
should name a client, an employer, a homelab host, or a private motivation. The
public docs use generic role names on purpose. Private context lives in
`PRIVATE.md`, which is gitignored and must stay that way.

## Scope right now

- Milestones M-1 → M9, ~110 h, ~18 weeks at 6 h/week. Ends at: "log into the
  VPN" works end-to-end, typos self-corrected. Details in `docs/SPEC.md` §11.
- **M4.1 (the test card) is the first real gate** — before M1, before M3. M-1
  (sim) and M4 (screen reader) are fully parallel and both start now.
- Two things here are genuinely unpublished and are the intended write-up:
  reading a laptop screen through nothing but photons well enough to drive an
  agent, and quantizing a dexterous hand's pose space to gripper-class data cost.
- Deliberately deferred: **M10, OrangePi as policy host** — parked until M9
  passes, because it's the most comfortable work in the project and therefore
  the most tempting substitute for the hard work. Also deferred: un-quantized
  8-DOF hand control, foundation VLA (SmolVLA/OpenVLA/π0), ROS 2, the deploy-box
  purchase (M4 decides), bimanual, sim pretraining at scale. Dropped: the mouse
  jiggler — already solved in hardware.

## Rules that must hold

- **The air gap is absolute.** No capture card, no USB, no video-out tap, no
  electrical contact with the target — ever. It is the security property and the
  project's reason to exist. When something has to give, it is never the air gap.
- **Credentials live in a proper secret store on the controller, never in
  source.** The whole point of physical actuation is that the secret never enters
  the target's software stack: no synthetic HID, no injected keystrokes, no agent
  process on the target.
- **Treat any target's screen contents as sensitive.** The deployment context is
  OT and regulated.
- **Don't disturb the GPU box's resident model.** It runs a single resident LLM
  deliberately, to avoid eviction thrash, and other tuned workloads depend on it.
  The fast verify loop (PaddleOCR) stays off the GPU box entirely; only
  occasional semantic calls touch the resident model. The card has no room for a
  second resident model — borrow the primary, don't stand up a rival.
- **Safety:** read the arm's safety guidance before power-on. Fasten it down.
  Know where the e-stop is.
- **Limits on what the agent may decide to do are deferred, not declined.**
  Decided 2026-07-15: progression rather than rules, while this is a hand poking
  a test laptop on a bench. Claude raises this again before Digit is pointed at a
  console anyone depends on — and before real or sensitive data goes in, hosting
  and access must be confirmed appropriate for it.

## How we work together

- Explain everything in plain language. I am the judge of what the product does,
  not how the code looks.
- For any significant change, describe the plan and wait for my OK before
  building.
- Every decision we make gets a row in `docs/DECISIONS.md`. Requirements live in
  `docs/SPEC.md`. Update them via `/update-spec` at the end of each working
  session.
- Before declaring anything finished, verify it: run the thing and check the
  change actually works, then walk me through what you checked.
- **Success is reliability, not speed.** A slow robot that always works beats a
  fast one that needs babysitting — babysitting is the original problem wearing
  a hat.
- **Sim never gets a vote on Gate M3.** Sim sag is a lower bound. It answers "can
  it reach and hold," never "can it type."
- Where two companion docs conflict, `docs/SPEC.md` wins and the conflict gets
  recorded rather than averaged. (Live example: `project-plan.md` says order the
  adapter in Week 0; `design-review.md` says sim-first. Sim-first wins.)

## Glossary (translate on first use)

| Term | Plain meaning |
|---|---|
| Repository | The project's master file cabinet, every prior version saved |
| Commit | Saving a dated version we can always go back to |
| Spec | The written SOP for the product — what it must do, so anyone can check the work |
| Diff | A marked-up draft showing exactly what would change |
| Refactoring | Reorganizing the file cabinet without changing what's in the folders |
| Tests | The quality checklist run before anything goes out the door |
| Deploy | Publishing the current version so other people can use it |
| DOF | Degrees of freedom — the number of independent ways a joint or hand can move |
| ACT / VLA | The two kinds of AI that could drive the hand: ACT learns by copying your demonstrations; a VLA is a bigger pre-trained model. ACT first |
| Imitation learning | Teaching by demonstration — you do it 50–200 times, it learns the pattern |
| Pose quantization | Teaching the hand ~10 fixed shapes instead of infinite freedom — the decision that makes the data cost affordable |
| Visual servoing | Watching where the finger actually is and correcting mid-move, like your eyes guiding your hand |
| Homography | The math that turns a photo of a screen taken at an angle into a straight-on view |
| OCR | Reading text out of a picture |
| Sag | The arm drooping under the hand's weight — the #1 risk, since the hand weighs exactly the arm's rated limit |
| Chording | Holding several keys at once (Shift+key, Ctrl+Alt+Del) — the sole justification for a multi-finger hand |
