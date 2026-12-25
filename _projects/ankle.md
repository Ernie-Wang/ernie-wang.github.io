---
layout: page
title: Ankle-Assist Device
description: A lightweight wearable device that helps older adults keep walking.
img: assets/img/ankle/device.png
importance: 1
year: 2026
category: research
---

Walking is one of the easiest ways to stay healthy, but ankle muscles get weaker with age. This makes it harder to push off the ground and lift the toes. We developed a lightweight ankle-assist device (1.25 kg with the battery) to help people walk farther with less effort.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.html path="assets/img/ankle/device.png" title="Device hardware" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.html path="assets/img/ankle/wear_front.jpg" title="Wearing the device" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Left: the device uses a servo motor, an IMU, and two pressure sensors under the foot. Right: a user wearing the device.
</div>

---

### How it works

**Mixed control.** The ankle needs different help at different moments of a step. We divide each step into five phases and switch between torque control, angular control, and free mode, so the device pushes when the user needs power and stays out of the way when the ankle should move freely.

**Phase recognition.** The device combines the IMU and pressure signals to find the current phase in real time. The weights of the sensor fusion are tuned with particle swarm optimization (PSO).

**Walking rhythm.** People slow down when they get tired, and a device that only follows the user will slow down too. We use a Hopf-oscillator-based central pattern generator (CPG) to gently keep the walking rhythm.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/ankle/mixed_control.png" title="Mixed control" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/ankle/graphical_abstract.png" title="Graphical abstract" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Left: the control mode used in each phase of a step. Right: summary of the system and the results.
</div>

### Results

- In treadmill experiments, the mixed control increased walking distance by 12% and reduced the heart rate change rate by 48% compared with no assistance.
- I wrote the real-time assist program in C and cut the response delay from 200 ms to 50 ms.
- We are now working with a manufacturer on mass-production issues to turn the device into a product.

### Publications

- Mixed-Control Ankle Assistance and Hopf-CPG Cadence Estimation for Walking Exercise Promotion, *Journal of Robotics and Mechatronics*, 2026. [[DOI]](https://doi.org/10.20965/jrm.2026.p1727)
- Development of a Mixed-control Ankle Assist Device with Sensor-fusion-based Phase Recognition for Walking Exercise Promotion, ICRA 2026. [[DOI]](https://doi.org/10.1109/ICRA57385.2026.11696155)
- Development of an Ankle Assist Device with Neural-Network-Based Gait Phase Recognition and Hopf-CPG-Based Walking-Cycle Facilitation, RO-MAN 2026. [[DOI]](https://doi.org/10.1109/RO-MAN72286.2026.11714568)

Figures are from our paper in the *Journal of Robotics and Mechatronics* (© Fuji Technology Press Ltd., [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/)).
