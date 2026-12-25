---
layout: page
title: Virtual Human for Exoskeletons
description: A simulated human that helps us train and test exoskeletons safely.
img: assets/img/exo/models.png
importance: 1
year: 2026
category: research
---

People react when they wear an exoskeleton, especially when they lose balance. These reactions are hard to include in simulation, and testing them with real people can be risky. In this project, we built a virtual human that walks with its own muscles, so an exoskeleton controller can learn from the user's reactions before anyone puts on the robot.

This work was published at RO-MAN 2026.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/exo/framework.png" title="Framework" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    The two training steps. In step 1, the muscle controller (MCN) learns to walk like a human. In step 2, it plays the role of the user while the exoskeleton controller (ECN) learns to help.
</div>

---

### How it works

**Step 1: teach the virtual human to walk.** We use a musculoskeletal model from MyoSuite with 80 leg muscles and 6 torso muscles, and we added arms to help it balance. A neural network learns to control the muscles with Soft Actor-Critic (SAC) in MuJoCo. To make the walking natural, the network follows a gait model built from the data of 138 people. We also use SEED-RL to run many simulations in parallel and speed up the training.

**Step 2: teach the exoskeleton to help.** We attach an exoskeleton with 6 actuators on each leg to the virtual human and keep the muscle controller fixed. The exoskeleton controller then learns to support the user, using only information that a real exoskeleton can measure easily.

<div class="row justify-content-sm-center">
    <div class="col-sm-5 mt-3 mt-md-0">
        {% include figure.html path="assets/img/exo/models.png" title="Virtual human" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm-7 mt-3 mt-md-0">
        {% include figure.html path="assets/img/exo/muscle_activation.png" title="Muscle activation" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Left: the virtual human without and with the exoskeleton. Right: normalized muscle activation of the simulation (solid line) and real people (dotted line) in one gait cycle.
</div>

### Results

- **Compared with real people:** we measured the muscle signals (EMG) of 6 participants walking at 1.8 km/h. The timing of the simulated muscles was closest to the participants for the two main ankle muscles, the tibialis anterior (TA) and the gastrocnemius (GAS). The simulated muscles usually worked harder than real ones, which is a gap we still need to close.
- **Support for weak muscles:** with the exoskeleton, the virtual human could walk without falling even when its muscle ability was below 60%.
- **Choosing motors:** the torque needed from the exoskeleton rises quickly as the muscles get weaker. This helps us choose motors that are strong enough but still light.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/exo/torque.png" title="Required torque" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Average (left) and maximum (right) torque needed at different levels of muscle ability. In the red area, the virtual human always falls without the exoskeleton.
</div>

### Publications

- Development of a Virtual Human Simulation for Exoskeleton Evaluation Using Deep Reinforcement Learning, RO-MAN 2026. [[DOI]](https://doi.org/10.1109/RO-MAN72286.2026.11714566) [[Appendix]](https://github.com/Ernie-Wang/RoMAN-2026-Appendix)
- Adaptive Gait Model with Hybrid Control for Mass Production Oriented Exoskeleton, ICARM 2024. [[DOI]](https://doi.org/10.1109/ICARM62033.2024.10715886)

Figures are from our RO-MAN 2026 paper, © 2026 IEEE.
