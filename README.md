# Fleet Teleop — VR Robot Teleoperation & Fleet Management

A browser-based system for **remote VR teleoperation of a robot fleet**. An operator wears a
Meta Quest headset, sees through the robot's stereo cameras, and controls the robot's **head
gaze, 7-DoF arms, and dexterous hands** in real time — the full **look → reach → grasp** loop —
all from a normal web app, over the public internet.

> **Status: working proof of concept.** The complete manipulation pipeline runs end-to-end and
> has been driven live in VR against a physics simulation, reachable over the internet through an
> ngrok tunnel. The "robot" today is a **Genesis simulation** of a Unitree H1 humanoid with
> Inspire hands; the distributed-systems seams around it (SFU, NAT traversal, MQTT/TLS, control
> over the network) are **real** — only the robot is simulated. See the full design in
> [FLEET_TELEOP_ARCHITECTURE.md](FLEET_TELEOP_ARCHITECTURE.md).

---

## Why I built this

I came across [Open-TeleVision](https://github.com/OpenTeleVision/TeleVision) and thought it was
genuinely one of the coolest things I'd seen — controlling a robot's hands and seeing through its
eyes in VR, with real active stereo vision. I wanted to understand how it actually worked by
building on it, and I had a question I was curious about: most VR teleoperation research is
**single-operator, single-robot, same-LAN** — one person, one robot, one Python process, all on
the same network. What would it take to turn that into something closer to a **web app you could
log into and use to operate a robot anywhere over the internet** — multiple robots, multiple
operators, auth and robot-locking, robots dialing out from behind home/cellular NAT?

Part of why this shape interested me is that I think VR-based remote control is useful for more
than collecting imitation-learning data (its original purpose). As robots get widely deployed, a
fleet will need a way for a human to **take over a robot in real time when it gets stuck out in
the wild** — the same way [Waymo](https://waymo.com/) has remote operators who can assist a car
that's confused. That kind of emergency-takeover / safety use case wants exactly this
architecture: many always-on robots dialing out from the field, an operator who can claim one and
drop into an immersive view to sort it out, then release it. So building it as a fleet web app
rather than a single-robot research script felt like the genuinely useful direction to push.

So this project is really a **learning exercise**: a way to get my hands on the fundamentals of
distributed real-time systems — WebRTC mechanics, SFU fan-out, pub/sub semantics, leases/locking,
backpressure, client-side prediction — by trying to extend a piece of research I admired into that
shape, and seeing how far I could get. The robotics core comes from their work; the parts I added
are the things I was curious whether I could pull off (below).

## What was accomplished

The upstream control path and the downstream video path both work end-to-end:

- **Stereo video → headset** over **WebRTC through a LiveKit SFU** (1→N broadcast; the robot
  uploads one stream regardless of viewer count), rendered per-eye in **WebXR**.
- **Head teleop** — operator head orientation → robot neck/gaze, closing the active-vision loop.
- **Arm teleop** — operator wrist 6-DoF pose → **7-DoF arm joints via Pinocchio damped-least-
  squares inverse kinematics**, with the IK choosing the elbow (real joint control, not a sim
  shortcut).
- **Hand teleop** — operator fingertips → **12 Inspire-hand joints via `dex_retargeting`** per-
  frame optimization.
- **Control transport** — raw operator poses streamed over a **lossy WebRTC DataChannel**
  (newest-wins) at ~60 Hz; all retargeting runs **on the robot edge**, so the cloud never sits in
  the realtime control loop.
- **Robot agent** — a containerizable agent running the video and control loops as **separate
  processes** bridged by a **shared-memory bus** (seqlock, newest-wins), behind a frozen
  cloud-facing contract and a swappable device adapter (sim today, ROS/hardware later).
- **Latency profiling** — the operator→robot→actuation path is instrumented; retargeting compute
  is ~3 ms (not the bottleneck), and the real costs were measured in the render/feedback path,
  cross-process bus residency, and ~50% pose loss on the control channel.

---

## Credit & attribution — Open-TeleVision

This project is **inspired by and builds directly on [Open-TeleVision](https://github.com/OpenTeleVision/TeleVision)**
(Cheng, Li, Yang, Yang, Wang — *"Open-TeleVision: Teleoperation with Immersive Active Visual
Feedback"*). Their work is the foundation this started from, and a large part of the **robotics
core is theirs, not mine** — I'm hugely grateful for it being open. Below is an honest split of
what I reused versus what I tried adding, because I think that distinction matters and I don't
want to claim more than I did.

**Reused / adapted from Open-TeleVision (and the libraries it builds on):**
- The **retargeting approach and math** — the WebXR Y-up → robot Z-up change-of-basis (my matrix
  is byte-for-byte their `grd_yup2grd_zup`), head-relative wrist position, fingers-relative-to-
  wrist preprocessing, and the overall "stream operator pose, retarget to joints" pipeline. My
  `Preprocessor` is a faithful port of their `VuerPreprocessor`.
- **`dex_retargeting`** for the dexterous-hand mapping (a separate library by Yuzhe Qin et al.,
  which Open-TeleVision uses) — I use it essentially as-is with the Inspire-hand config.
- The **Genesis simulation setup** — the Unitree H1 + Inspire-hands scene, the house environment,
  and the per-eye stereo (left image → left eye, right image → right eye via layer masks) all
  follow their examples.
- The **multi-process + shared-memory** pattern for isolating the sim/render loop.

**Things I was curious whether I could extend, and tried:**
- **Re-platforming it as a web app.** Open-TeleVision drives the browser scene graph from Python
  over a websocket (vuer), which is great for research. I wanted to see if I could move it to a
  self-contained **WebXR client in TypeScript** (Next.js + react-three-fiber + @react-three/xr) —
  one app that's browser *and* VR, with a single login and deploy, so you could imagine actually
  logging into it.
- **Stretching the single-LAN loop toward an internet-scale, multi-robot shape.** This was the
  main thing I wanted to learn: separating the connection into purpose-built planes (WebRTC video
  via an SFU, WebRTC DataChannel for control, MQTT telemetry, HTTPS/SSE for session management),
  doing retargeting on the robot edge so the cloud stays out of the realtime loop, having robots
  **dial out through NAT** instead of living on the same network, and sketching a fleet model with
  auth, robot-locking via leases, and session lifecycle. (Designed in full; video + control +
  retargeting are implemented and working, the fleet/session plane is scaffolded — see the
  architecture doc.)
- **Adding real 7-DoF arm inverse kinematics (Pinocchio DLS).** Open-TeleVision's sim floats the
  bare hands and teleports them to the wrist pose, which is perfect for their research focus. I
  was curious what it'd take to drive actual arm joints to follow the wrist (and let the IK choose
  the elbow), closer to how it'd work on real hardware, so I gave it a go.
- **The web/VR debugging along the way** — e.g. tracking down the WebXR `VideoTexture` "black
  world" bug (immersive sessions suspend `requestVideoFrameCallback`), and instrumenting
  end-to-end latency across the two-process agent to see where the time actually goes.

If you want to see the original active-stereo-vision + imitation-learning research that makes the
robotics side possible — the genuinely hard and novel part — go read their paper and repo. It's
excellent, and this wouldn't exist without it.

---

## Repo layout

This folder is **not** a git repo; each subfolder is its own repo.

```
fleet-teleop/
├── FLEET_TELEOP_ARCHITECTURE.md   # the design spec — read this first
├── progress_snapshots/            # per-milestone "what & why" writeups
├── robot-agent/                   # (git repo) runs ON the robot; Genesis sim today, hardware later
└── web-app/                       # (git repo) monorepo: Next.js web/ + FastAPI services/
```

### `robot-agent/`
The process that runs on the robot and faces the cloud through a **frozen cloud-facing contract**
(publishes video to the SFU, consumes control, telemetry to MQTT). Behind that contract is a
swappable **device adapter** — today a Genesis sim of a Unitree H1 + Inspire hands that we treat
as "the real world"; later, real hardware over ROS 2. Runs **edge retargeting** (arm IK + hand
retargeting) so the cloud is not in the realtime control loop. See architecture §12, §14, and the
Retargeting / Sim-vs-real sections.

### `web-app/`
Monorepo, two independent deployments:
- `web/` — **Next.js** app: management UI, login, robot list, the **WebXR** teleop session page
  (react-three-fiber + @react-three/xr), session-management/claim API, SSE status.
- `services/` — **FastAPI** service for heavy, latency-tolerant processing (VLA/WAM policies,
  training, data processing). Scaffolded for later.
