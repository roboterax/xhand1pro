# XHAND1 Pro · In-Hand Object Rotation

#### Sim-to-real reinforcement learning — project overview

In this project, a **21-DoF XHAND1 Pro dexterous hand** is trained with reinforcement learning in NVIDIA Isaac Sim to perform **in-hand object rotation**: without letting go, the fingers coordinate to "regrip" and keep the object in the palm turning continuously. The trained policy is then **transferred zero-shot to the real hardware**. **No camera is used at any point** — the robot relies only on its own joint angles and fingertip touch.

> **Real-robot in-hand rotation**

![XHAND1 Pro rotating a cylinder in hand on the real robot](../media/research/inhand-rotation-real.gif)

Full video (72 s, no sound):

🎬 [xhand1pro_inhand_rotation.mp4](../media/research/inhand-rotation-real.mp4) (4.7 MB)

---

### 1. Overview: what was achieved

In one sentence: the robot hand learned dexterous in-hand rotation, and it reproduces the skill reliably on the real hardware.

On the real robot the system currently achieves:

| Capability | Description |
|-|-|
| **Touch-only, "blind" manipulation** | The policy reads only 21 joint angles + 21 target angles + 5 fingertip contact forces — **no camera, no motion capture**; the object state is inferred entirely from the time series of "feel" |
| **Any orientation** | Simulation covers arbitrary initial orientations over the full SO(3); on the real hand the object can be rotated 360°, and light objects can be rotated with the palm facing down without dropping |
| **Zero-shot transfer** | The policy network is deployed on the real hand **without any fine-tuning** |
| **Robust to objects** | One policy handles cylinders of Ø32–48 mm with different heights and weights; no retraining when the object changes |
| **Continuous and stable** | Continuous rotation on the real hand for **more than 2 minutes** without dropping (limited by joint temperature rise, not by the policy) |
| **Lightweight deployment** | Only a regular CPU + direct EtherCAT connection; one-command Docker environment; **no GPU required** |

The project **independently built the full chain — training framework, task modeling and real-robot deployment —** on RobotEra's own XHAND1 Pro hardware.

---

### 2. Why in-hand rotation is hard — and worth doing

Grasping only requires "hold it and don't drop it". In-hand manipulation requires **continuously changing the object's pose without letting go**: some fingers release to reach new contact points while the others keep the object stable, so the contact state switches rapidly and the force balance changes constantly. The difficulty comes from three places:

1. **Contact dynamics cannot be modeled analytically.** Friction, rolling and sliding at 20+ contact points cannot be planned explicitly with classical control — exactly where reinforcement learning shines: the policy "practices" its way to the skill in simulation.
2. **Perception is severely limited.** The object is wrapped by the hand and largely occluded from view. This project uses no vision at all, forcing the policy to infer the object state from **time series of touch and joint signals** — the same way a person can roll walnuts in the hand with eyes closed.
3. **The sim-to-real gap is largest here.** Contact-rich tasks are the most sensitive to simulation error (friction, latency, sensor noise). Reproducing the skill reliably on real hardware is itself evidence that the whole transfer method works.

**Its value goes beyond rotation itself.** The capabilities this pipeline validates — large-scale simulation training, touch-only manipulation and zero-shot transfer — carry over directly to real tasks such as flipping workpieces, screwing and assembly. **A new task ≈ a new object and reward function in simulation; the training and deployment chain stays the same.** That is the basis for turning a "single skill" into a "skill factory".

---

### 3. Technical approach at a glance

The method is a four-step pipeline, but **only the last network is deployed on the real robot**:

> **Four-step pipeline (training in simulation → zero-shot on the real robot)**

![Pipeline: domain randomization, teacher and student training in simulation, then zero-shot deployment on XHAND1 Pro](images/inhand-rotation-en/FijEbjIJPoNc2QxZ9VocbwWAnqd.png)

| Step | What it does | Why it matters |
|-|-|-|
| ① Teacher RL | 20,000 hands learn by trial and error in parallel in simulation (PPO), with access to "privileged information" | Learns fast, high ceiling |
| ② Domain randomization | The physical parameters of every environment are randomized | Source of robustness; key to zero-shot transfer |
| ③ Student distillation | Train a "blind student" that imitates the teacher using only observations available on the real robot | Removes the privileged information the real robot cannot get |
| ④ Evaluation and checkpoint selection | Quantitative evaluation under many conditions; keep the most robust policy | Breaks the "good in sim ≠ good on hardware" trap |

Each step is explained below.

---

### 4. Algorithm details

> This section contains algorithm details and a few formulas. **Readers who don't work on RL can read only the bold takeaway of each subsection** and skip the formulas without losing the big picture.

#### 4.1 Problem formulation (observations / actions / reward)

Before a machine can "learn", "turning an object" has to be translated into a form it can process: **what it can see at each step (observation), what it can do (action), and what counts as doing well (reward).** Once these three are defined, the rest is left to large-scale trial and error.

The task is modeled as a partially observable Markov decision process (POMDP) with a control frequency of 20 Hz.

**Observation space.** A single-frame observation `oₜ ∈ ℝ⁴⁷` concatenates three parts: joint angles `q ∈ ℝ²¹`, previous target angles `q_tgt ∈ ℝ²¹`, and fingertip normal contact forces `f ∈ ℝ⁵` (with smoothing and latency modeling to match the real sensor behavior). The policy input is the stack of the last 3 frames `[oₜ₋₂, oₜ₋₁, oₜ] ∈ ℝ¹⁴¹`; the student network additionally consumes a proprioceptive history `Hₜ ∈ ℝ³⁰ˣ⁴⁷` (about 1.5 s). **The observation contains no object pose, no vision and no gravity direction** — these are latent variables that must be inferred from the time series.

**Action space and low-level control.** The action `aₜ ∈ ℝ²¹` is an increment of the joint target angles: `q_tgt ← clip(q_tgt + (1/24)·aₜ, joint limits)`. Incremental, small steps give naturally smooth motion. Target angles are sent to a torque PD controller with joint torque `τ = k_p·(q_tgt − q) + k_d·(−q̇)`, `k_p=10, k_d=0.3`. Physics runs at 240 Hz in simulation, and an action is applied every 12 steps (decimation).

**The reward function** is a weighted sum. The main term is the angular velocity about the target axis (clipped to suppress "fling it for points" behavior); the rest are regularizers:

```Plain
rₜ = 2.5·clip(ω_axis, ±0.5) − 0.3·‖v_obj‖ − 0.4·‖q − q_grasp‖ − 0.1·‖τ‖ − 0.5·Wₜ + 0.003·bₜ
```

In order: rotation incentive, object linear-velocity penalty, deviation-from-grasp-pose penalty, torque penalty, work penalty `Wₜ`, and palm-contact bonus `bₜ`. The episode terminates as soon as the object leaves the stable region by more than 2.5 cm in the palm frame — **sparse termination is itself the strongest anti-drop signal**. Episodes last at most 20 s (400 steps).

#### 4.2 Teacher: reinforcement learning with privileged information (PPO)

**Step one: train an all-seeing teacher in simulation.** It can read the object's true physical properties directly (impossible on the real robot), which is exactly why it learns fast and well; this "cheating" ability is later taken over by the student.

The teacher is an actor-critic policy `π_θ(a | o, z)`. The privileged information `c ∈ ℝ⁹` (object displacement 3 + friction 1 + mass 1 + center of mass 3 + size 1) is first compressed by an encoder `g` into a 9-D latent `z = g(c)` (priv-MLP [256,128,9]), then concatenated with the observation features and fed into the actor backbone (MLP [512,256,128], Gaussian policy output) and the critic.

Training uses **PPO's clipped surrogate objective**:

```Plain
L(θ) = 𝔼[ min( ρₜ(θ)·Âₜ , clip(ρₜ(θ), 1±ε)·Âₜ ) ] ,  ρₜ = π_θ / π_θ_old ,  ε = 0.2
```

The advantage `Âₜ` is estimated with GAE (γ=0.99, λ=0.95), with value bootstrapping and normalization. The learning rate adapts to the KL divergence (target KL 0.02, base lr 1e-3), plus 0.01 entropy regularization to maintain exploration. Rollout horizon 8, minibatch 32768, 5 epochs per iteration, with observations, values and advantages all normalized. Privileged information lets the teacher "see the answer", so it converges fast with a high ceiling — but the real robot has no access to `z`, which leads to distillation.

#### 4.3 Domain randomization — where robustness comes from

The idea is not to "make the simulation more accurate", but to let the policy **see enough versions of "reality"** that the real robot is just another random sample. Each parallel environment randomizes its physical parameters independently:

| Randomized | Real-world uncertainty it covers |
|-|-|
| Object size / mass / center of mass | Different objects, uneven density |
| Surface friction, motor PD gains | Material wear, motor-to-motor variation and thermal drift |
| Initial orientation (full SO(3)) | The hand placed in any pose |
| External disturbances + sensor noise/latency | Collisions, non-ideal real sensors |

Domain randomization plays a second role: it is the "textbook generator" for distillation (4.4). Because the physical parameters change every episode, the student **must** learn to estimate them from the touch time series in order to imitate the teacher well — robustness and state estimation in one go.

#### 4.4 Student: latent-regression distillation (HORA / RMA paradigm)

**The real robot has no all-seeing view, so a second network — a student that relies only on feel — is trained to "guess", from the recent manipulation history, what the teacher knew from privileged information. This student is what ultimately runs on the real robot.**

Technically, distillation freezes the teacher and replaces its privileged encoder `g` with an **adaptation module**`φ` that only consumes proprioceptive history: the student estimates `ẑ = φ(Hₜ)` from the history `Hₜ` and feeds `ẑ` in place of `z` into **the same actor backbone**.

> **Teacher–student distillation**

![Teacher-student distillation: the student estimates the teacher's latent vector from the observation history](images/inhand-rotation-en/QtNEbIU80oxTwOx9a58ccrt9nCg.png)

The adaptation module is a **temporal convolutional network (TConv)**: a per-frame channel transform first (two `Linear(47)` layers + ReLU), then three 1-D convolutions over the 30-frame time axis (**kernels 9/5/5, strides 2/1/1**) aggregating to `47×3`, and finally a linear projection to the 9-D `ẑ`.

The distillation target is **latent regression** — the student's estimate is pulled toward the teacher's privileged latent, rather than imitating actions directly:

```Plain
L_adapt = 𝔼‖ φ(Hₜ) − z_teacher(c).detach() ‖²
```

The key is that it is **on-policy**: the student controls the rollouts itself (the DAgger idea), so it sees the states it causes and learns to recover from its own errors. This avoids the distribution shift of "only watching the teacher's perfect trajectories, then landing in unseen states after one mistake". After about 480 million distillation steps, the student's actions almost match the teacher's, yet its input contains no privileged information. **This student is what gets deployed** — about 1.3 MB, real-time on a CPU.

#### 4.5 Checkpoint selection — distillation is not the finish line

Sibling policies trained with the same recipe but different random seeds **have almost identical simulation curves, yet can behave very differently on the real robot** (the project calls this the "seed lottery"). So the model cannot be chosen by simulation reward. The project built batch quantitative evaluation that measures drop rate, rotation speed, turns per episode, reversal rate and action smoothness under various friction conditions, and keeps the candidates with "lowest drop rate under friction perturbation + smoothest actions" (the two metrics most predictive of real-robot transfer). The final choice is made by testing on the real robot.

---

### 5. From simulation to the real robot: four key alignments

Between "it rotates in simulation" and "it rotates on the real robot" lie four layers of engineering alignment. This is where contact-rich tasks test skill the most.

**① Control mode, aligned exactly.** In simulation the policy drives the fingers through an explicit torque PD controller. The XHAND SDK's default position-control mode does not use kp/kd, so it behaves differently. The real hand is therefore driven in the SDK's **MIT torque mode**, with **the same formula, units and parameters as in simulation (kp=10, kd=0.3)** — the foundation that makes "zero-shot" possible.

**② Touch alignment.** On the real hand only the front of each fingertip is tactile, not the sides or back, and on some fingers the readings stay close to zero because of the contact geometry; the simulation had once treated the whole fingertip as a tactile surface. Such a mismatch puts the policy **out of distribution (OOD)** and causes abnormal behavior (for example, the object being rubbed and climbing along its axis). The fix is to make what the simulation "feels" match the real distribution — and this step produced the project's best real-robot model.

**③ Warm-start grasp.** The policy assumes the object is already held in the palm at the start. The real robot reproduces this initialization: it closes the fingers along a predefined trajectory and only hands over to the policy once the fingertip touch confirms a stable grasp (≥2 fingers in contact), aligning the **starting distribution**.

**④ Observation pipeline alignment.** Joint-angle normalization ranges, physical-unit calibration of touch (single-point calibration using water of known weight as a reference mass), frame rate and history length — each is checked between the simulation and real implementations, with diagnostic tools as a safety net.

---

### 6. Training scale

- **20,480** parallel environments on 4× NVIDIA L20, with 4 random seeds in parallel; the teacher converges in ≈300 million steps, student distillation takes ≈480 million steps; full gravity, no curriculum, trained directly on full SO(3).
- The deployed network is ≈1.3 MB with 20 Hz control; the object window for stable rotation is Ø32–48 mm × height 26–38 mm (most stable around Ø40 mm).

---

### 7. Limitations and lessons learned

As a project summary, here are the pitfalls we hit and the conclusions we drew — they guide future work more than the successes do:

- **Simulation score is not real-robot performance.** A geometrically more "refined" tactile scheme (frontpad V2) achieved the project's highest score in simulation, yet failed on the real robot. The post-mortem showed that tactile channels that carried signal in simulation were constantly zero or pure drift on the real hand — the student had learned to rely on channels that do not exist on the real robot. **Lesson: however good the simulation metrics, first verify that the observation distribution matches the real robot.**
- **Simulation does not predict seed-to-seed differences on hardware.** The "seed lottery" calls for multi-seed training plus quantitative evaluation to pick checkpoints, rather than betting on a single seed.
- **Hardware is not a constant.** A different hand has different tactile gains and must be recalibrated. The deployment flow needs built-in per-hand calibration and hardware self-checks; otherwise hardware issues get misdiagnosed as algorithm issues.
- **Silent bugs are the most dangerous.** The hardest real-robot problems are those that "raise no error but behave wrongly" (such as a control mode that ignores kp/kd). Comparing against a trusted reference is faster than guessing.

---

### 8. Milestones

| Stage | Milestone |
|-|-|
| Infrastructure | Isaac Sim / Isaac Lab environment; URDF→USD asset conversion + 21-DoF task modeling; end-to-end grasp → train → distill → visualize pipeline |
| First closed loop | Full bring-up of EtherCAT communication, joint mapping and touch calibration; control alignment via the MIT torque mode |
| Main goal reached | Continuous, stable rotation on the real robot for 2 minutes |
| Any orientation | Upgraded to full SO(3); object size window extended |
| Touch alignment | Best real-robot model: 360° + light objects rotated upside down |
| Ongoing iteration | Tactile scheme iteration, hardware diagnostic toolchain |

---

### 9. Summary and outlook

The project closed the full loop of "reinforcement learning in simulation → zero-shot deployment on the real robot", achieving vision-free in-hand rotation in any orientation on a 21-DoF dexterous hand, and produced a reusable training pipeline, deployment package and diagnostic tools.

Next steps:

- **Close the tactile blind spot**: add fingertip shear-force observations so the blind policy can "see" the object starting to slide along its axis;
- **Generalize across hands**: standardize per-hand calibration and hardware self-checks to lower the cost of multi-hardware deployment;
- **Transfer to other tasks**: move the pipeline to real tasks such as screwing to test the "skill factory" idea.
