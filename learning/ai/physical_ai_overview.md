# Physical AI Overview

[日本語](physical_ai_overview_jp.md) · [Repository](../../README.md)

A one-page map of physical AI: how a robot turns sensor data into motion through perception, planning, and control, and where newer ideas such as vision-language-action (VLA) models, world models, and sim-to-real transfer fit. It is written for engineers who know software or embedded systems and want a base for later, more detailed notes. Facts were checked against the sources listed at the end in December 2026; model names and numbers change quickly, so recheck them before relying on them.

In short:

- Physical AI is AI that acts in the real world. A robot repeats four steps: sense, understand, decide, and move.
- The classic approach builds each step separately. A VLA model instead learns to go from camera images and an instruction to motion in one model.
- World models and simulation are mainly practice grounds: they produce training data and test the robot before it moves for real.

Terms used below:

- **Physical AI:** AI that lets a machine perceive, understand, and act in the physical world, such as a factory robot, a humanoid, or a self-driving car. NVIDIA uses this term; robotics research often says *embodied AI*.
- **Policy:** the function that maps what the robot observes to the action it takes next. A policy can be hand-written code, a learned neural network, or a mix.
- **Embodiment:** a specific robot body: its joints, sensors, and actuators. A policy trained on one embodiment does not automatically work on another.
- **End effector:** the part that touches the world, such as a gripper or a hand.
- **Degrees of freedom (DoF):** the number of independent ways a robot can move. A typical arm has 6 or 7; a humanoid has dozens.
- **Foundation model:** a large model trained on broad data that can be adapted (fine-tuned) to many tasks.

## Overall structure

Physical AI has two loops. The **runtime loop** runs on the robot many times per second. The **development loop** runs mostly in data centers and produces the policy that the runtime loop uses.

```mermaid
flowchart LR
    subgraph RT["Runtime loop: on the robot (edge computer)"]
        S["Sensors<br/>Cameras, LiDAR, IMU,<br/>joint encoders, force"] -->|"Raw signals"| P["Perception<br/>Objects, poses, map"]
        P -->|"World state"| PL["Planning<br/>Task and motion"]
        PL -->|"Target trajectory"| C["Control<br/>Joint commands"]
        C -->|"Torque / position commands"| A["Actuators<br/>Motors, grippers"]
    end
    A -->|"Changes the world"| W["Physical environment"]
    W -->|"New observations"| S

    subgraph DEV["Development loop: data center and workstation"]
        D["Data<br/>Real demonstrations,<br/>simulation, generated video"] --> TR["Training<br/>Imitation / reinforcement learning"]
        SIM["Simulator and world model<br/>Test and generate data"] --> D
        TR -->|"Candidate policy"| EV["Evaluation<br/>Simulation, then hardware"]
        EV -->|"Failures become new data"| D
    end
    EV -->|"Deploy the policy"| PL
```

How to read the diagram:

- Solid arrows inside the runtime box are the classic **sense → plan → act** pipeline. Each arrow is data handed from one stage to the next.
- The loop closes through the physical environment: an action changes the world, and the sensors observe the result. This feedback is what separates physical AI from a chatbot, which only produces text.
- The development box is where policies are made. Simulation and world models generate data and test policies before the hardware sees them.
- The "Deploy the policy" arrow points at Planning because, in the classic design, learned components replace or support individual stages. In a VLA design (described below), one learned model can cover perception, planning, and part of control at once.

**Example: "Put the red cup in the sink."** A camera image and the instruction go to perception, which finds the cup and its pose. Planning chooses the steps (reach, grasp, lift, move, release) and a collision-free arm path. Control turns that path into motor commands about 100 to 1,000 times per second while correcting for errors read from the joint encoders. If the cup slips, the next camera frame shows it, and the loop adjusts.

## Components

### Sensors and perception

- **Responsibility:** turn raw sensor signals into a description of the world that later stages can use: which objects are where, how the robot is posed, and what is free space.
- **Implementation form:** drivers plus vision models (object detection, segmentation, depth and pose estimation) and state estimation such as SLAM (simultaneous localization and mapping) or sensor fusion filters.
- **Execution environment:** the robot's edge computer; camera data usually enters through MIPI CSI-2 or USB and is processed on the GPU.
- **Input / output:** images, point clouds, IMU, joint angles, force readings → object list, poses, a map, or learned feature vectors.
- **Loading / invocation:** runs continuously at sensor rate; downstream stages read its latest output.

Camera hardware and bring-up on Jetson are covered in [MIPI CSI-2](../embedded/mipi_csi.md) and [Jetson AGX Orin peripherals](../embedded/jetson_agx_orin_peripherals.md). Timing matters: if perception output is 100 ms old, the controller acts on where the cup *was*.

### Planning

- **Responsibility:** decide what to do and how to move. **Task planning** chooses the sequence of steps; **motion planning** finds a trajectory that reaches the goal without collisions and within joint limits.
- **Implementation form:** search and optimization libraries (for example, sampling-based planners or trajectory optimization), behavior trees or state machines, and increasingly an LLM or VLM that breaks an instruction into steps.
- **Execution environment:** the robot's computer; heavy task reasoning can also call a remote model.
- **Input / output:** world state and a goal → a sequence of steps and a target trajectory (positions and velocities over time).
- **Loading / invocation:** runs when a new goal arrives or when the world changes enough to make the current plan invalid (replanning).

### Control

- **Responsibility:** make the actuators follow the planned trajectory, reacting to disturbances faster than planning can.
- **Implementation form:** classic controllers (PID, impedance control, model predictive control) and, for legged robots, often a learned locomotion policy trained with reinforcement learning.
- **Execution environment:** a real-time loop on the robot, sometimes split between the main computer and motor-driver microcontrollers connected over CAN, EtherCAT, or similar buses.
- **Input / output:** target trajectory and measured joint states → torque, current, or position commands.
- **Loading / invocation:** runs at a fixed high rate (hundreds to thousands of Hz) regardless of what planning is doing.

### Classic modular stack and end-to-end learning

There are two ways to build the runtime loop, and real systems often mix them.

```mermaid
flowchart TB
    subgraph MOD["Modular stack"]
        M1["Perception model"] --> M2["Planner"] --> M3["Controller"]
    end
    subgraph E2E["End-to-end policy (VLA)"]
        V1["Camera image + instruction"] --> V2["One learned model"] --> V3["Action chunk"]
        V3 --> V4["Low-level controller"]
    end
```

- **Modular:** each stage is designed and tested on its own, and failures are easier to locate. The interfaces between stages, such as an object list or a waypoint path, are fixed by engineers. Frameworks such as ROS 2 connect the stages as separate nodes that exchange messages over topics.
- **End-to-end:** one model learns the mapping from pixels and words to actions from data. It can handle situations that are hard to describe in hand-written rules, but it needs a lot of demonstration data and is harder to debug.
- **Mixed (common in practice):** a learned policy produces short-horizon targets, and a classic low-level controller still enforces joint limits and safety stops.

### Vision-language-action (VLA) models

- **Responsibility:** take camera images and a natural-language instruction and directly output robot actions, so that the knowledge in large vision-language models (VLMs) can be used for control.
- **Implementation form:** a pre-trained VLM backbone, fine-tuned on robot trajectories, plus an **action head** that turns the model's internal representation into actions.
- **Execution environment:** training on data-center GPUs; inference on the robot's GPU or a nearby server.
- **Input / output:** images (often from several cameras), instruction text, and the robot's joint state → an **action chunk**, a short sequence of future end-effector or joint targets.
- **Loading / invocation:** called in the runtime loop at a fixed rate; a low-level controller executes the chunk while the next one is computed.

How actions are represented is the main design difference:

| Approach | How it works | Examples |
| --- | --- | --- |
| Discrete action tokens | Each action dimension is split into bins, and the bins are mapped to tokens, so the model "writes" actions like text | RT-2 (Google DeepMind, 2023); OpenVLA (2024), 7B parameters, 256 bins per dimension |
| Continuous actions (diffusion or flow matching) | A separate network generates smooth continuous actions conditioned on the VLM's features | π0 (Physical Intelligence, 2024), up to 50 Hz control |
| Dual-system | A slow "System 2" VLM interprets the scene and the instruction; a fast "System 1" network generates motor actions | GR00T N1 (NVIDIA, 2025): VLM at 10 Hz, action module at 120 Hz on an L40 GPU, chunks of 16 actions; Helix (Figure AI, 2025) |

Concrete figures from the papers: OpenVLA was trained on 970k robot demonstrations from Open X-Embodiment and outperformed the 55B-parameter RT-2-X by 16.5 percentage points of task success across 29 tasks. Its authors also showed that LoRA fine-tuning and quantization let it run on consumer GPUs.

Limitations to keep in mind:

- A VLA is trained for the embodiments in its data. Moving it to a new robot usually needs fine-tuning on that robot's demonstrations.
- Latency and rate matter more than for chatbots. A large model that runs at 2 Hz cannot catch a falling object; dual-system designs exist largely for this reason.
- Success rates in papers are measured on specific task sets and hardware. They are not general guarantees.

### World models

- **Responsibility:** predict how the world will change, especially in response to actions. A world model answers "if the robot does this, what will happen next?"
- **Implementation form:** a learned generative model, from small latent-state models to large video-generation models (world foundation models).
- **Execution environment:** mostly data-center GPUs; small variants are aimed at edge devices.
- **Input / output:** current observation (images, video, sometimes sound or text) and optionally an action → predicted future observations or latent states.
- **Loading / invocation:** used during development to generate training data, to train a policy "inside the model," or to evaluate a policy without hardware. Some designs also call it at runtime to compare possible actions before acting.

Two examples show the range:

- **"World Models" (Ha and Schmidhuber, 2018):** a small system with three parts. V (a variational autoencoder) compresses each frame into a short vector; M (a recurrent network) predicts the next vector from the current one and the action; C (a tiny controller) chooses actions. C can be trained entirely inside M's "dream" and then tested in the real environment.
- **NVIDIA Cosmos:** a family of world foundation models that generate physically plausible video. Cosmos 3, announced on May 31, 2026, combines reasoning, world generation, and action prediction in one open "omnimodel" across text, images, video, sound, and actions, with Super, Nano, and Edge variants for quality, speed, and edge use. Cosmos Transfer turns simulator output into photorealistic synthetic data.

How it relates to the other parts: a simulator computes the future from explicit physics equations and 3D models, while a world model learns the future from data. A VLA maps observations to actions; a world model maps observations and actions to future observations. Models that combine both directions are an active research area and the topic of a later note.

### Simulation and sim-to-real

- **Responsibility:** let policies be trained and tested safely and in parallel before they run on hardware.
- **Implementation form:** physics simulators with rendering, such as NVIDIA Isaac Sim and the Isaac Lab training framework built on it, plus task definitions and randomization settings.
- **Execution environment:** workstation or data-center GPUs; thousands of simulated robots can run in parallel on one GPU.
- **Input / output:** robot model, scene, and policy actions → simulated sensor data, physics states, and rewards.
- **Loading / invocation:** the training script steps the simulator, collects data, and updates the policy; evaluation scripts replay the policy on new scenes.

The **sim-to-real gap** (reality gap) is the mismatch between simulation and the real robot. NVIDIA's Isaac Lab course groups its causes into five areas:

| Cause | Examples |
| --- | --- |
| Dynamics | Mass, inertia, friction, contact |
| Observations | Camera calibration, lighting, sensor noise, latency |
| Actuation and control | Motor strength, backlash, control delay |
| Task setup | Object pose and geometry, reset accuracy |
| Software and interfaces | Units, joint ordering, coordinate frames, control frequency |

Two strategies deal with the gap:

- **Reduce it:** measure the real system and make the simulator match, for example by estimating friction and actuator delay (system identification).
- **Make the policy tolerate it:** randomize plausible ranges of mass, friction, lighting, and delay during training (domain randomization), add noise and history to observations, and fine-tune on a small amount of real data.

A good result in simulation is only a candidate. Transfer counts as successful only after the policy works on the target hardware. Many real failures come from the last row of the table, such as a swapped joint order, rather than from learning itself.

### Data

- **Responsibility:** supply examples of good behavior for training.
- **Implementation form:** datasets of recorded episodes: synchronized camera frames, joint states, actions, and often a text description of the task.
- **Execution environment:** recorded on robots or in simulation; stored and processed in data centers.
- **Input / output:** robot sessions, simulations, and videos → training datasets.
- **Loading / invocation:** read by training jobs; failures found in evaluation lead to new collection.

Sources differ in cost and in how closely they match the target robot. The GR00T N1 paper describes them as a pyramid:

```mermaid
flowchart TB
    R["Top: real robot data<br/>Teleoperation on the target robot<br/>Most specific, most expensive"]
    SY["Middle: synthetic data<br/>Simulation and generated video"]
    H["Base: human videos and web data<br/>Largest, no robot actions recorded"]
    R --- SY --- H
```

- **Teleoperation:** a person controls the robot (for example with a VR headset or a leader arm) while every step is recorded.
- **Shared datasets:** Open X-Embodiment pools demonstrations from many labs and robot types so that one model can learn across embodiments.
- **Synthetic data:** generated in simulation or by world models. In GR00T N1, 88 hours of real teleoperation data were expanded into 827 hours of generated video.

### Edge computer

- **Responsibility:** run the runtime loop on the robot itself, within its power and heat limits and without depending on a network connection.
- **Implementation form:** an embedded GPU module and its software stack, such as NVIDIA Jetson with JetPack.
- **Execution environment:** inside the robot.
- **Input / output:** sensor streams and the deployed policy → actuator commands.
- **Loading / invocation:** boots with the robot and starts the perception, planning, and control processes.

| Module | AI compute (vendor figure) | Memory | Power |
| --- | --- | --- | --- |
| Jetson AGX Orin 64GB | 248 INT8 TOPS (sparse) | 64 GB LPDDR5, 204.8 GB/s | 15–60 W |
| Jetson AGX Thor (T5000) | 2,070 FP4 TFLOPS (sparse) | 128 GB LPDDR5X, 273 GB/s | 40–130 W |

NVIDIA positions Thor for running VLA and other generative models on humanoids and claims 7.5 times the AI performance of AGX Orin. Vendor peak figures use different number formats (INT8 versus FP4) and sparsity, so they are not a direct measure of how fast a particular model will run. The Orin interfaces that connect sensors and motor drivers are described in [Jetson AGX Orin peripherals](../embedded/jetson_agx_orin_peripherals.md), and local model inference in [Local LLM inference environments](local_llm_environment.md).

### Relation to AI agents

This mapping is an interpretation, not a standard definition. The [AI agent architecture](agent_architecture.md) note describes a harness that loops between an LLM and tools. A robot can be built the same way at the task level:

| AI agent (software) | Physical AI (robot) |
| --- | --- |
| LLM proposes the next tool call | VLM or task planner proposes the next skill, such as "grasp cup" |
| Tool runs and returns a result | A VLA policy or motion controller runs the skill on hardware |
| Tool result returns to the context | New camera frames show whether the skill worked |
| Harness enforces permissions | Safety layer enforces joint limits, speed limits, and emergency stops |

The key difference is that physical actions cannot be undone and happen in real time. A wrong file edit can be reverted; a dropped cup cannot. That is why the control and safety layers stay fast, local, and conservative even when a large model makes the high-level decisions.

## References

- NVIDIA, [What Is Physical AI?](https://www.nvidia.com/en-us/glossary/physical-ai/) (glossary).
- Wikipedia, [Vision-language-action model](https://en.wikipedia.org/wiki/Vision-language-action_model) (overview of action representations and models).
- Open X-Embodiment Collaboration, [Open X-Embodiment: Robotic Learning Datasets and RT-X Models](https://arxiv.org/abs/2310.08864), 2023.
- Kim et al., [OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/abs/2406.09246), 2024.
- Black et al., Physical Intelligence, [π0: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164), 2024.
- NVIDIA, [GR00T N1: An Open Foundation Model for Generalist Humanoid Robots](https://arxiv.org/abs/2503.14734), 2025.
- Ha and Schmidhuber, [World Models](https://arxiv.org/abs/1803.10122), 2018.
- NVIDIA, [Cosmos world foundation models](https://www.nvidia.com/en-us/ai/cosmos/) and [NVIDIA Launches Cosmos 3](https://nvidianews.nvidia.com/news/nvidia-launches-cosmos-3-the-open-frontier-foundation-model-for-physical-ai) (May 31, 2026).
- NVIDIA, [Getting Started with Isaac Lab: Simulation to Reality](https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-lab/latest/robot-learning-fundamentals/08-simulation-to-reality.html).
- NVIDIA, [Isaac Lab: A GPU-Accelerated Simulation Framework for Multi-Modal Robot Learning](https://arxiv.org/abs/2511.04831), 2025.
- NVIDIA, [Jetson Thor](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-thor/) and [Jetson AGX Orin](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/) product pages.
- ROS 2 Documentation (Jazzy), [About Nodes](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Nodes.html).
