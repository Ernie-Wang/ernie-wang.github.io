---
layout: page
title: VR Walking Game
description: A game that makes walking exercise more fun, controlled by your feet or head.
img: assets/img/vrwalk/cover.jpg
importance: 1
year: 2026
category: research
---

Many people know that walking is good for them, but it is hard to keep going when it feels boring or tiring. In this project, we turned walking exercise into a game. The user wears a display and a pair of shoes with sensors, and their walking moves an avatar in a virtual world.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/vrwalk/easy_game.jpg" title="Easy level" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/vrwalk/difficult_game.jpg" title="Difficult level" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    The walking game in an easy scene (left) and a difficult scene (right). The user turns and jumps to avoid obstacles.
</div>

---

### System

The system has four main parts: a wearable gait indicator, a head-mounted IMU camera, a wearable display, and a game built with Unity. The gait indicator uses pressure sensors in the shoes to find the current phase of a step, and it can also give vibration cues to guide the user's walking.

The user can control the avatar in two ways:
- **Foot posture control:** raise the toes or heels to turn and jump.
- **Head orientation control:** move the head to turn and jump.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/vrwalk/control_modes.png" title="Control modes" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/vrwalk/gait_indicator.png" title="Gait indicator" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Left: how head and foot motions control the avatar. Right: how the gait indicator reacts to each phase of a step.
</div>

### Results

We ran a pilot study with four young adults. Foot control increased the calories burned per kilometer, but the users walked a shorter distance than in normal walking. Head control kept the LF/HF ratio, a heart-rate measure related to arousal, higher than walking without the game. The next step is to test the system with older adults.

### Publications

- A VR game-based interactive walking system using wearable gait indicator: A pilot study on user engagement and control modalities, *Multimedia Tools and Applications*, 2027. [[DOI]](https://doi.org/10.1007/s11042-026-22071-2)
- Development of Visual Assist Systems Using Mixed Reality for Promoting Walking Exercise, ASSIST 2025. [[DOI]](https://doi.org/10.1007/978-3-032-15271-8_7)
- Development and Application of an Exercise-promoting System for the Elderly with a Gait Indicator, CBS 2024. [[DOI]](https://doi.org/10.1109/CBS61689.2024.10860443)
