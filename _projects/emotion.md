---
layout: page
title: Emotion Recognition
description: Reading emotions from body signals to make rehabilitation better.
img: assets/img/emotion/system_struct.png
importance: 1
year: 2025
category: research
---

Rehabilitation robots can correct a patient's motion, but most of them do not know how the patient feels. In this project, we studied how to recognize emotions from physiological signals such as brain waves (EEG), so that a walking-assist robot can adjust the exercise to the user's condition.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/emotion/system_struct.png" title="System structure" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    The feedback system we aim for. The robot recognizes the user's state and adjusts the walking parameters to keep the user in a positive mood and good physical condition.
</div>

---

### Method and results

We describe an emotion with two values: valence (how pleasant it is) and arousal (how excited the person is). Using the public DEAP dataset, which has signals from 32 participants, we compared two preprocessing methods (short-time Fourier transform and wavelet transform) and three networks (DNN, DenseNet, and LSTM).

The best result came from an LSTM with the wavelet transform. It reached 88% accuracy for valence and 90% for arousal in the 3 × 3 classification.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.html path="assets/img/emotion/emotion_map.png" title="Emotion map" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    The emotion map with valence and arousal.
</div>

### Publications

- Development of emotion recognition for rehabilitation feedback system using wavelet transform and LSTM, *ROBOMECH Journal*, 2025. [[DOI]](https://doi.org/10.1186/s40648-025-00322-5)
- Using Wavelet Transform and LSTM for Emotion Recognition as Feedback for Rehabilitation System, ICAM 2024. This talk was a finalist for the Best Presentation Award.

Figures are from our work published in the *ROBOMECH Journal* ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
