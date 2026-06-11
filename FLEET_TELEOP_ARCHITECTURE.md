# Robotic Fleet Management — VR Teleoperation: Architecture & Design Spec

> Design document for a production-style **robotic fleet management web app**, whose
> first feature is **remote VR teleoperation** of fleet robots (for data collection and
> emergency takeover/safety). This repo (Open-TeleVision) is **reference context only** —
> it shows the single-operator/single-robot/same-LAN research pattern; most of its code
> does not carry over. This document captures the agreed architecture to build against.
>
> Status: design locked, pre-implementation. Message schemas and exact channel wire
> formats are intentionally deferred to implementation (see §13).

---

## 1. Goals & scope

### Product
- A web app where a user logs in and lands on a home page of robot-management options
  (teleop, training mgmt, deployment, testing, …). For now only **teleoperate** is wired up.
- **Teleop page**: lists robots available for teleop takeover. Clicking one opens a session page.
- **Session page** (only usable through a VR headset): the operator sees through the robot's
  stereo cameras, and controls the robot's **manipulation** (arms + hands) via VR-tracked
  arm/hand motion. The operator exits via an in-VR affordance (designed to be
  motion-disambiguated from teleop motion — see §11). On exit, return to the teleop home page.
- **Capture**: the video + trajectory of each session is automatically stored on the backend.

### In scope (now)
- Manipulation teleop (arms + dexterous hands), egocentric stereo video feedback.
- Multi-robot fleet, multi-user, auth, robot availability/locking, session lifecycle, capture.

### Out of scope (now, but design must not preclude)
- **Locomotion** — explicitly deferred; design should leave room for it later.
- Full reconnection/failover handling (we rely on lease expiry instead — see §9).
- Trust-based arbitration of control conflicts (FCFS for now).

### Learning goal (drives tradeoffs)
> **Understand the fundamentals of distributed real-time systems, using AWS where it helps.**
Half the point of the project is learning. Prefer managed services for genuinely
undifferentiated heavy lifting (NAT traversal/TURN, broker ops), but keep the **transferable
fundamentals** exposed (WebRTC mechanics, MQTT/pub-sub semantics, device PKI, backpressure,
client-side prediction). Avoid services that hide concepts behind a console with high lock-in
unless cohesion is worth more than the learning.

---

## 2. Platform decision: Web app + WebXR (not native VR)

- **Decision:** one **Next.js** web app. Normal management pages are standard React/HTML;
  the teleop session route enters **immersive VR via WebXR**. Mixed browser + VR access for free,
  single auth/session/deploy.
- **WebXR is what this already is** — vuer (the reference repo's frontend) is a WebXR experience.
  "A web app where some pages are VR" is not a compromise; it's the native shape of WebXR.
- **WebXR requires a user gesture to enter immersive mode** (an "Enter VR" button) — cannot auto-enter.
- **Drop vuer for production.** vuer is a Python process remote-controlling the browser scene graph
  over a websocket — great for research, wrong for a product. Own the WebXR client in JS/TS with
  **react-three-fiber + @react-three/xr** (mainstream React WebXR stack; fits Next.js natively).
  The React page renders the `<XR>` canvas, reads hand/head pose from hooks, paints the robot's
  video onto plane(s), and ships pose data over our own protocol.
- **Stereo rendering**: left image → left eye, right image → right eye, via per-eye **layer masks**
  (the reference repo does this with `layers=1` / `layers=2` on two `ImageBackground`s —
  see `teleop/TeleVision.py:171,189`). In three.js this is camera layer masks per eye, or the
  WebXR Layers API for efficiency.
- **Headset baseline = Quest** (Quest 3 / Quest Pro): strongest WebXR + hand-tracking support.
  **Vision Pro = best-effort** (Safari WebXR is newer/gated, weaker hand tracking). Design to
  Quest's capabilities as the baseline.
- **Why not native (Unity/visionOS):** native buys compositor control, foveated rendering,
  full-rate hand tracking, passthrough, heavy 3D — none of which this workload needs. The teleop
  page is a **stereoscopic video monitor + a motion-capture device**; that's the WebXR sweet spot.
  Native would mean a separate engine/language, app-store/MDM distribution, and a parallel
  auth/update pipeline for one feature. Revisit only if WebXR latency proves unacceptable for
  safety-critical takeover, or we need tightly-fused high-fidelity AR overlays (phase 3+).

---

## 3. What WebXR gives us (tracking fidelity)

Per the WebXR **Hand Input API**, each hand exposes **25 joints**, each with full **6DoF** pose
(position + orientation) in world space:
- `wrist`, then per finger `metacarpal → proximal → intermediate → distal → tip`
  (thumb has no `intermediate`): thumb(4) + four fingers(5×4=20) + wrist(1) = 25.
- This equals the reference repo's `leftLandmarks`/`rightLandmarks` (75 = 25×3, flattened to positions).
- Plus the **head** 6DoF pose from the viewer pose (the `CAMERA_MOVE` / `head_matrix`).

**Tracked input vector per frame:** `{ head pose, left wrist pose, right wrist pose,
left 25 finger joints, right 25 finger joints }`.

**Not available from WebXR:** shoulder, **elbow**, torso. There is no upper-limb skeleton.
- **Elbow is never measured.** The robot's arm **IK** chooses the elbow to reach the commanded
  wrist pose. Human and robot arm geometries differ anyway, so wrist-following + IK is correct,
  not a workaround. (Human elbow would only matter for whole-arm posture matching in clutter —
  not needed now; would require native body tracking, off the WebXR path.)
- **Gripper open/closed** is trivially derived: thumb-tip↔index-tip distance (pinch) for a
  parallel-jaw gripper, or finger-curl average for power grasp. Full dexterous mapping uses
  `dex_retargeting` (§7-retargeting).

---

## 4. The four communication planes

The core reframe: **the robot connection is not one thing.** Different flows have different
physics; each gets the right primitive. Do **not** pick one transport for everything.

| Plane | Direction | Rate | Latency | Fan-out | Loss tolerance | Primitive |
|---|---|---|---|---|---|---|
| **Video** | robot → viewers | 30–60 fps | hard real-time | 1→N | drop, don't buffer | WebRTC via **SFU (LiveKit)** |
| **Control** | operator → robot | ~60 Hz | hard real-time | strictly 1→1 | newest-wins | WebRTC **DataChannel** |
| **Telemetry** | robot → backend/dashboards | 1–30 Hz | soft | 1→N | mostly reliable | **MQTT / AWS IoT Core** |
| **Session mgmt** | app ↔ backend | on event | soft | n/a | reliable + ordered | HTTPS + SSE |

Connections are **separated by purpose**:
- **Media/control plane (per active operator):** one WebRTC peer connection — video down (via SFU),
  control DataChannel up. Exists only while teleoperating.
- **Data plane (always-on, per robot):** MQTT/IoT Core for telemetry + heartbeats + control-plane
  events, fanning out to dashboards. Independent of whether anyone is controlling.
- **App plane:** HTTPS request/response (list robots, request claim, release) + SSE for
  server-pushed status changes (robot available/unavailable/offline).

Why split: telemetry must survive when no operator is connected; video must not block on control
reliability; session events need ordered reliability that media doesn't.

---

## 5. Video plane — WebRTC via an SFU (LiveKit)

- Raw WebRTC is peer-to-peer and does **not** fan out. "One stream, many viewers, no
  bidirectionality" (broadcast, not a group call) is realized by an **SFU (Selective Forwarding
  Unit)**: robot publishes **one** upstream track; the SFU forwards copies to N subscribers.
- **Shields the robot**: it uploads one stream regardless of 1 or 50 viewers. Justifies the SFU
  even before multi-viewer matters.
- **View-only vs view+control** is purely whether that user also gets a control DataChannel —
  same media subscription either way.
- **Authz lives in our backend**, independent of transport: we gate access by **minting (or
  withholding) a room/access token** that the SFU enforces.
- **Do NOT push video through a generic message bus** (SNS/SQS/Kafka/MQTT) — wrong tool, latency
  and cost explode. "Video pub-sub" = SFU; "data pub-sub" = MQTT. Keep them mentally separate.
- **Choice: LiveKit** (managed LiveKit Cloud now; **OSS escape hatch** — same API self-hostable
  later to learn the guts with zero lock-in cost). Preferred over Kinesis Video WebRTC (rougher
  DX, AWS-proprietary signaling) unless full AWS cohesion becomes the priority.
- **Publish-on-demand**: only run the upstream stream while someone is actually watching — robots
  are **always-on**, and SFU pricing/bandwidth assumes bursty human usage (see §8 cost trap).

---

## 6. Control plane — WebRTC DataChannel (not webhooks)

- A 60 Hz pose stream is **not** an event stream. Repeated HTTP webhooks are wrong (per-request
  overhead, no ordering, stale commands pile up). Reject webhooks for control.
- **Use the DataChannel on the operator's existing WebRTC connection.** UDP-based; configure
  `ordered: false, maxRetransmits: 0` so **stale commands drop, newest wins** — exactly the
  semantics a control loop wants. Co-locates the most latency-sensitive uplink with the most
  latency-sensitive downlink on one NAT-traversed path.
- **WebSocket = acceptable simpler fallback** (TCP, reliable/ordered) but suffers head-of-line
  blocking under loss (a dropped *old* command delays newer ones — opposite of desired). Fine on
  clean networks; this is a **reversible** decision — start with whichever ships, upgrade later.
- **Strictly 1→1**: exactly one operator commands a robot at a time (enforced by the lock, §9).
- With edge retargeting (§-Retargeting), what crosses this channel is **raw operator pose**
  (head + wrist + fingertips), which is tiny; retargeting happens on the robot.

---

## 7. Telemetry plane — AWS IoT Core (MQTT)

- The genuinely **pub-sub-shaped** flow: battery, health, sensor readings, pose state, **heartbeats** —
  constantly pushed, many consumers (operator UI, monitoring dashboard, logger), always-on.
- **AWS IoT Core** = managed **MQTT broker**:
  - Per-device **X.509 mutual-TLS** identity + per-device policies + fleet provisioning
    (transferable PKI/device-auth learning, not just a console).
  - Topics like `robots/{id}/telemetry`, `robots/{id}/health`, `robots/{id}/heartbeat`.
  - **Device Shadow** = managed last-known-state doc per device (reported vs desired).
  - **Rules Engine** routes messages to Lambda / S3 / Timestream / DynamoDB for logging & alerts.
- **AWS pub-sub map (context):** SNS = notification fan-out; SQS = decoupling queues; EventBridge =
  event bus w/ routing rules (good for session/control-plane events); Kinesis/MSK = high-throughput
  durable logs (overkill for PoC). For *devices specifically*, IoT Core is the fit.
- **Inside the robot, ROS 2 / DDS is the pub-sub** — don't reinvent it. A **bridge node** is the
  seam: subscribes to ROS topics (camera, telemetry) → publishes to cloud (SFU, MQTT); subscribes
  from cloud (control) → republishes onto ROS control topics.

---

## 8. Cost trap (design-time awareness)

Managed real-time services are metered assuming **bursty human usage**; **our robots are always-on**,
a completely different cost shape.
- IoT Core: per **message** + per **connection-minute** + per **rule action**. A robot at 30 Hz
  telemetry ≈ **2.6 M messages/day per robot**. Won't bite at PoC scale, but design to:
  - **batch/throttle** telemetry; don't push 30 Hz when 5 Hz monitors fine.
- SFU: per **participant-minute** + **egress bandwidth** → **publish-on-demand** (only stream while watched).

---

## 9. Session lifecycle, locking, and the unhappy paths

### State machine (per robot)
`offline → available → claimed → streaming → released (→ available)`
- Core invariant (the one that matters): **a robot is inaccessible for teleop if someone is
  already teleoperating it** (mutual exclusion).

### Claim / lock
- The lock is a **distributed lock** and **cannot live in a stateless route** (serverless instances
  don't share memory). It lives in a **shared store** (DB row on `robots`, or Redis/DynamoDB).
- **Race resolution = first-come-first-serve** via an **atomic compare-and-set** (DB conditional
  update / Redis `SETNX`). Trust-based priority later only changes the *arbitration rule*, not the
  mechanism.

### Lease, not flag (self-healing — this is how we "ignore" drops safely)
- Make the claim a **lease with a TTL that must be renewed by a heartbeat**, not a boolean flag.
- The **heartbeat we already send with telemetry is the renewal signal**. If renewals stop
  (robot *or* operator gone), the lease **expires** and the robot auto-returns to `available`.
  Self-healing; no special-case drop handler needed.

### Operator-drop vs robot-drop (not the same case)
- **Robot drops:** operator fine, no video; lock can clear; flag robot `offline`.
- **Operator drops** (headset/browser/network dies): **robot is fine but still "claimed" and now
  uncontrolled.** Without a lease this lock **never releases** → robot permanently inaccessible.
  The lease TTL is precisely what prevents this — a stuck lock is worse than a dropped session and
  directly violates the core invariant.
- **Full reconnection logic is out of scope** for now; the lease makes drops *non-corrupting*,
  which is all the PoC needs.

### Status fan-out (runtime shapes)
- **Stateless Next.js routes** handle request/response (list robots, request claim, release).
- A **long-lived stateful service** consumes the MQTT telemetry/heartbeat stream, maintains current
  robot status + leases, and **fans out to clients over SSE**. SSE needs a persistent process —
  *not* a stateless lambda/route. Two different runtime shapes; pick the right one per job.

---

## 10. Robot connectivity & deployment

### No inbound URL — the robot dials out
- Robots sit behind NAT/firewalls on cellular/office wifi with dynamic IPs. **Do NOT expose a
  public inbound URL per robot** (security + reachability nightmare).
- The **robot dials *out*** and holds persistent outbound connections to the cloud (to the SFU for
  media, to the MQTT broker for data). **Cloud→robot travels back over those open connections.**
  The **cloud** has the stable endpoints; the robot **registers itself**.
- This is *why* WebRTC's ICE/STUN/**TURN** exists — to traverse that NAT for media.

### Delivery (the one genuinely deferrable decision — pure mechanism, touches no interface)
- **Balena** (known): fleet OS + containerized OTA + built-in VPN + remote access. Strong PoC default.
- **AWS IoT Greengrass**: AWS edge runtime, pairs natively with IoT Core + X.509 (the AWS-cohesive path).
- **Viam**: a whole "cloud platform for robot fleets" (WebRTC, auth, fleet, teleop OOTB) — study as
  prior art / possible build-on.
- Connectivity-only (PoC-grade): Tailscale/WireGuard, cloudflared/ngrok tunnels.
- **Recommendation:** containerize the agent now; run it directly for the PoC; introduce
  Balena/Greengrass only when hardware exists — or register a Raspberry Pi / local Linux VM as a
  device to learn the OTA path early.

---

## 11. The in-VR exit affordance (UX safety note)

- Exit must be **disambiguated from teleop motion** so the operator can't accidentally trigger it
  (or accidentally knock something over while trying to exit).
- Approach TBD (e.g., hover-over-button + dwell/click), but the principle is fixed: the exit gesture
  must be **distinct from manipulation motion** in the tracking space. Keep it out of the natural
  manipulation envelope.

---

## 12. Monorepo & deployment topology

```
repo/
  web/        # Next.js web app (own client + server). UI, auth, session mgmt, SSE, claim API.
  services/   # Pure server-side Python. HEAVY, latency-tolerant robot logic:
              #   VLA / World-Action-Model policies, training, data processing.
              #   (NOT realtime retargeting — that moved to the robot edge, see Retargeting.)
  agent/      # Robot agent (containerized) — runs on the robot (or laptop sim today).
              #   WebRTC publisher + control DataChannel consumer + edge retargeting +
              #   MQTT client + heartbeat. Device adapter behind a frozen cloud contract.
```
- **Two separate deployments** out of one repo: (1) the web app (client+server), (2) the Python
  services. Proven pattern; no reason to change.
- **`agent/` is its own deployable artifact** (container), delivered to robots via §10.

> Note on **edge retargeting**: retargeting is cheap (a few ms/frame), so it runs **on the robot
> agent**, not in cloud `services/`. Consequence: **the cloud falls out of the realtime control
> loop entirely.** Realtime = peer-to-peer (operator ↔ robot via SFU/TURN). Cloud = signaling, auth,
> lease, media relay, capture, and heavy ML only.

---

## 13. Contracts to pin early (deferred to implementation, but load-bearing)

Channel wire formats and most schemas can emerge during coding, **except** these two, which many
components depend on simultaneously — pin them first:
1. **Control message schema** — operator pose payload on the DataChannel
   (head pose + L/R wrist pose + L/R fingertip joints; units, frame conventions, timestamp, seq#).
2. **Claim/lock API** — request-claim / renew-lease / release semantics + the shared-store record shape.

---

## 14. Robot-side concurrency

- The video-publish loop and the control-read/retarget loop are **independent and concurrent**.
- Use **multiprocessing (or separate ROS 2 nodes), not threading:**
  - **GIL**: CPython threads don't run Python bytecode in parallel; the safety-critical
    control/retarget loop must not stall behind the video encoder's Python time (both release the
    GIL in C-heavy parts, but contend on Python parts — that contention is jitter we can't afford).
  - **Isolation**: separate processes get separate cores; a video-pipeline CPU spike can't jitter
    control. (The reference repo already runs vuer in its own process with POSIX `shared_memory` +
    `multiprocessing.Array` bridging — `teleop/teleop_genesis.py:54-61` — the pattern is right.)
- **Cleaner framing: let ROS 2 be the process model.** Camera/encoder and controller are naturally
  separate nodes = separate processes over DDS. The cloud **bridge node** spans DDS↔cloud.
- If the video publisher is a native GStreamer/Rust pipeline, the GIL argument evaporates anyway
  (and long-term it often is native).

---

## Retargeting — how teleop actually works

Two **separate** problems, two mechanisms; the research reused mature methods (the paper's novelty
was **active stereo vision** + the imitation-learning system, not the retargeting):

1. **Hand/finger retargeting** (human fingertips → dexterous hand joints) — `dex_retargeting`
   (reference: `teleop/teleop_hand.py:55`). Per-frame **optimization**:
   > minimize over `q`: ‖robot keypoint vectors(q) − scale · human keypoint vectors‖² + smoothness
   - Matches **scale-invariant task vectors** (handles hand-size mismatch), adds a **temporal
     smoothness** term (`β‖q − q_prev‖²`, kills jitter), enforces **joint limits**, solved with SQP
     (NLopt) in a few ms. (This is the hardened version of the naive "gradient-descent to match
     relative positions" approach — same family, with scale-invariance + smoothing + limits.)
2. **Arm retargeting** (human wrist 6DoF → arm joints) — **inverse kinematics**. Wrist pose is the
   **end-effector target**; a numerical IK solver (damped-least-squares / QP, typically
   Pinocchio-based on the real robot) finds arm joints and **chooses the elbow**. The sim example
   cheats — it floats the hand at the wrist pose via `set_actor_root_state`
   (`teleop/teleop_hand.py:204-206`) — but on real hardware it's a real IK solve.
3. **Head** → drives the active neck/camera orientation (`head_rmat`), closing the visual feedback loop.

**Preprocessing** (reference `teleop/Preprocessor.py`): change-of-basis from WebXR **Y-up** to robot
**Z-up**, wrist poses computed **relative to head**, fingertip landmarks **relative to wrist**.

Per frame the retargeting black box: **in** `{head pose, L/R wrist pose, L/R fingertips}` →
**out** `{neck angles, L/R arm joints (IK), L/R hand joints (dex_retargeting)}`.

### Data flow & the Hz math (rate hierarchy)
Hard rule: **the stabilizing loop is local and fast; the network only carries setpoints at sensor rate.**

```
Headset hand/head tracking ........ ~60 Hz   (Quest hand-tracking ceiling; not a choice)
        │  raw pose over control DataChannel (tiny payload)
Edge retargeting (on robot agent) . ~60 Hz   (must finish < 16.6 ms/frame; IK + hand opt = few ms)
        │  emits TARGET joint config (arm q + hand q + neck) — POSITIONS, not torques
        ▼
Robot low-level controller ........ 500 Hz – 1 kHz  (LOCAL to the robot)
        │  PD / impedance position tracking; interpolates between the 60 Hz setpoints
        ▼
Motors
```
- **What's sent to the robot is target *positions*, not torques**, at ~60 Hz. The onboard PD/impedance
  loop turns targets into torques at 500 Hz–1 kHz and does the fast stabilization.
- **Never stream commands at 1 kHz over the network.** Setpoints at ~60 Hz (sensor-limited); the kHz
  servo loop **must** be local. This is the hard reason control can't live in the cloud — both the
  rate and latency make remote stabilization infeasible. Cloud sends *intent*; robot *stabilizes*.
- **60 Hz is a sensor ceiling** (Quest hand tracking) — retargeting faster buys nothing on input.
- **Learned policies** (future) slot in as an alternative setpoint producer at ~10–50 Hz with
  **action chunking** (predict a short horizon, execute open-loop) to tolerate inference latency.

### Latency budget
- **Glass-to-glass video** (the latency that governs "feel"): capture → H264 encode (few ms) → up to
  SFU → fan-out → down → decode → display ≈ **~100–250 ms over WAN**.
- **Control path**: hand tracked → network to robot → retarget (local) → actuate ≈ **~50–150 ms**.
- Operator's perceived closed loop = control path **+** waiting to see the result via video; **video
  dominates**.
- Separately, the headset's own head→display motion-to-photon must stay **< ~20 ms** (local
  compositor, avoids nausea) — but the *robot camera* following the head is gated by the full round
  trip, hence visible active-vision lag.

---

## Latency improvement — client-side prediction / extrapolation (optional, measured layer)

Inspired by multiplayer-game dead-reckoning/client-side prediction. **Build the base case first;
this is an optional layer added only if measurements justify it.**

### What it actually masks (reframed for edge retargeting)
- Retargeting is now local and fast, so prediction is **NOT** masking compute — it masks **network
  jitter and packet loss in the ~60 Hz pose stream** from operator → robot. The robot waits on the
  *next pose packet*, not on a slow retarget.

### Mechanism
- **Predict in human-pose space, then retarget the prediction** — extrapolate wrist pose + fingertips
  forward, then run the cheap local retargeting on the predicted pose. **Do not extrapolate joint
  angles directly** (can sail past joint limits / produce invalid configs the retargeter would reject).
- **Velocity-stability gating** ("n consecutive frames with consistent direction"): only extrapolate
  when recent motion is consistent; when motion is erratic, **hold** instead.
- **Constant-velocity (1st-order) only.** Avoid acceleration-aware (2nd-order) — it overshoots, and on
  a physical arm overshoot is a real collision.

### Robots ≠ Fortnite (safety reshapes the details)
- **Mispredictions have physical consequences** (the gripper actually moves in the real world). So:
  - **Hard extrapolation-horizon cap**: predict only a few tens of ms forward; if no fresh pose
    arrives, **ramp to a hold**, don't keep dead-reckoning. Holding on stale data > extrapolating on it.
  - **No hard "snap" corrections.** A snap = velocity/torque spike = the dangerous case. Within the
    error threshold, correct **smoothly + bounded**. Beyond threshold, it signals something broke
    (lost tracking / big network gap) → **freeze / ramp-to-hold + flag** ("connection degraded"),
    *not* a jerk. The threshold picks **correct-vs-safe-hold**, not smooth-vs-snap.
- **Layering (don't double-count):** the low-level **PD loop already interpolates** smoothly between
  60 Hz setpoints at ~1 kHz. Prediction is a *higher* layer that only engages when setpoints **stop
  arriving**; on a healthy link it stays dormant.

### Is it even necessary?
- Once retargeting is local, prediction earns its keep **only** if the operator→robot link has
  meaningful jitter/loss. On a clean link, 60 Hz setpoints + PD interpolation already feel smooth.
- **Plan: build base case → instrument the real link (jitter, loss, effective pose rate) → decide.**
  Derive thresholds/horizon from the **measured jitter distribution**, not guesses. Safety properties
  (horizon cap, safe-hold-instead-of-snap) are baked in from the start regardless.

---

## Sim-vs-real: keep it out of the stack entirely

- **Today the "robot" is a Genesis sim of a house running on the dev laptop** (reference:
  `teleop/teleop_genesis.py`, `teleop/house.py`). This must **not** change the stack.
- **Principle:** freeze the **robot agent's cloud-facing contract** (publishes video to LiveKit,
  telemetry to IoT Core, consumes control, registers identity). Everything cloud-side talks only to
  that contract and **cannot tell what's behind it.** Behind it sits a swappable **device adapter**:
  - **Now:** drives the Genesis sim in-process (reads stereo frames it renders into shared memory —
    `teleop/teleop_genesis.py:90-97` — applies control to the sim robot).
  - **Later:** drives real hardware (ZED cameras, motor controllers, likely over ROS 2).
- **Make the difference one localized adapter, not an architectural change.** Use a clean
  `DeviceBackend` interface now (sim impl); ROS is the future hardware impl of the same interface.
  **ROS-in-sim is deferred** (extra plumbing, not needed yet; doesn't touch the cloud contract).
- **Hold these to preserve the learning + parity:**
  1. **Containerize the agent from day one** — "runs on my laptop" and "runs on the robot via Balena"
     become the same artifact, different host.
  2. **Keep agent and sim as separate processes even on one laptop.** Do NOT wire the sim into the
     backend with in-process calls — that erases the distributed-systems learning. Force the real
     seams (LiveKit over the internet, IoT Core over MQTT/TLS, control over the network).
  3. **A laptop behind a home router is a faithful robot** — it exercises real NAT traversal (TURN
     earns its keep) and a real internet MQTT/TLS connection. The network is real; only the robot is faked.

---

## Capture / storage

- Each session's **video + trajectory** is stored on the backend (DB / bucket / datalake — TBD).
- **S3** is the default sink for blobs; trajectory + metadata to a DB; route via IoT Core Rules Engine
  / the stateful service. **Video and trajectory may be captured at different points** and must be
  **time-aligned** (carry timestamps/seq# on the control schema, §13).
- Capture is **not** in the realtime loop — it's a cloud responsibility on the latency-tolerant side.

---

## Consolidated stack

| Concern | Choice | Notes |
|---|---|---|
| Web app | **Next.js** | management UI + session mgmt + SSE + claim API |
| VR client | **WebXR via react-three-fiber + @react-three/xr** | drop vuer; Quest baseline |
| Video | **WebRTC via LiveKit (SFU)** | 1→N broadcast; token authz; managed, OSS escape hatch; publish-on-demand |
| Control | **WebRTC DataChannel** (newest-wins) | WebSocket fallback; raw pose, retargeted on edge |
| Telemetry / data plane | **AWS IoT Core (MQTT, X.509)** | heartbeats, health, Device Shadow, Rules Engine |
| Session/status fan-out | **HTTPS + SSE** (stateful service) | lease-based lock in shared store (DB/Redis/DynamoDB) |
| Retargeting | **edge (robot agent)** — IK (arms) + `dex_retargeting` (hands) | cloud falls out of realtime loop |
| Heavy ML (`services/`) | **Python** | VLA / WAM policies, training, data processing |
| Robot agent | **containerized**, device-adapter pattern | sim backend now, ROS/hardware later |
| Delivery | **Balena** (or Greengrass if full-AWS) | deferrable; pure mechanism |
| Capture | **S3** + DB | time-aligned video + trajectory; out of realtime loop |
| Auth | own / **Cognito** | TBD |

---

## Build order (suggested)

1. **Robot agent skeleton** + frozen cloud contract; Genesis sim behind a `DeviceBackend` interface;
   containerized; separate process from any backend.
2. **Video path**: agent publishes one WebRTC track to LiveKit; a web viewer subscribes (token authz).
   Get stereo onto the headset via WebXR.
3. **Control path**: DataChannel up (raw pose); **edge retargeting** (IK + `dex_retargeting`) → local
   controller; verify the 60 Hz setpoint / local-PD rate hierarchy.
4. **Telemetry + heartbeat** over IoT Core; the stateful status service; **SSE** to the web app.
5. **Session lifecycle**: list robots, **claim via atomic CAS**, **lease renewal via heartbeat**,
   release; the state machine + in-VR exit affordance.
6. **Capture**: time-aligned video + trajectory to S3 + DB on session end.
7. **Instrument** the operator→robot link; **only then** decide on the prediction layer.
8. Delivery (Balena/Greengrass) when hardware exists.

---

## Deferred / open items

- Exact channel wire formats + message schemas (except the two in §13).
- Control transport final call: DataChannel vs WebSocket (reversible; measure).
- SFU final call: LiveKit Cloud vs self-hosted LiveKit (start Cloud).
- Auth provider (own vs Cognito).
- Capture sink specifics (DB vs bucket vs datalake; schema; retention).
- In-VR exit UX (gesture/dwell design).
- Prediction layer: build only if measured jitter/loss justifies it.
- Locomotion (whole feature) — left room for it; not designed yet.
- Trust-based control arbitration (replaces FCFS) — mechanism unchanged, rule changes.
- ROS 2 introduction (real hardware) — `DeviceBackend` impl; doesn't touch the cloud contract.
