# UT Robomasters – Supercap Power Stage Modeling

<a name="slide-01"></a>

## About the slides

**Supercap Technical Lead** Egan Wang (ew23776)

**Contributing members** Timothy Yeap, Ethan Chu, and Heath Luebsen

[Original PowerPoint (50 slides)](https://github.com/ut-ras/rm_electrical-supercap_v2/blob/878771c1db8d96f51e0c3c5127372fb73e3c168b/UT%20Robomasters%20%E2%80%93%20Supercap%20Power%20Stage%20Modeling.pptx)

1. [Basics of the converter](Supercap-Converter-Basics)
2. [Reverse charging and boost mode](Supercap-Reverse-Charging-and-Boost-Mode)
3. [Disturbance rejection and robustness](Supercap-Disturbance-Rejection-and-Robustness)
4. [Sensing implementation](Supercap-Sensing-Implementation)
5. [Kalman filtering](Supercap-Kalman-Filtering)
6. [MSPM0 implementation](Supercap-MSPM0-Implementation)

Each topic links to the original slide. Keep those handy for plot labels, schematics, and equations marked for review.

[View slide 1](./assets/power-stage-modeling/slide-01.png)

<a name="slide-02"></a>

## PLECS toy model

This screenshot shows the toy model as it looked when the slides were made. Open [Power Stage Simulation - Toy Model.plecs](https://github.com/ut-ras/rm_electrical-supercap_v2/blob/878771c1db8d96f51e0c3c5127372fb73e3c168b/Sims_and_Design/Circuit%20Simulations/Power%20Stage%20Simulation%20-%20Toy%20Model.plecs) in PLECS. Ask Egan if you get stuck on part of the model.

[![Original PLECS screenshot comparing feed-forward PI control and PI-squared control](./assets/power-stage-modeling/toy-model.png)](./assets/power-stage-modeling/toy-model.png)

[View slide 2](./assets/power-stage-modeling/slide-02.png)

<a name="slide-03"></a>

## What to know first

The deck assumes some familiarity with SRA calculations, ideal transformer models, Laplace transforms, transfer functions, and closed-loop systems. Be comfortable with KVL, KCL, algebra, and differential and integral calculus.

[View slide 3](./assets/power-stage-modeling/slide-03.png)
