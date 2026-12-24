# UT Robomasters – Supercap Power Stage Modeling

The supercap power stage moves energy between the supercapacitor bank and the battery/load connection. It stores excess energy in the supercaps and releases it when the load needs it. The bridge and current controller need to handle both directions.

These notes follow Egan’s presentation from the converter model to current control, then through measurement noise, sensor timing, state estimation, and the MSPM0 implementation plan.

<a name="slide-01"></a>

## About the slides

**Supercap Technical Lead** Egan Wang (ew23776)

**Contributing members** Timothy Yeap, Ethan Chu, and Heath Luebsen

[Original PowerPoint (50 slides)](https://github.com/ut-ras/rm_electrical-supercap_v2/blob/878771c1db8d96f51e0c3c5127372fb73e3c168b/UT%20Robomasters%20%E2%80%93%20Supercap%20Power%20Stage%20Modeling.pptx)

## Start here

| I want to understand… | Read | What it builds toward |
| --- | --- | --- |
| How the bridge controls current | [Basics of the converter](Supercap-Converter-Basics) | The toy model and feed-forward plus PI control |
| How energy gets back out of the supercaps | [Reverse charging and boost mode](Supercap-Reverse-Charging-and-Boost-Mode) | Current direction, reverse-current limits, and the state-space model |
| How real signals and parts differ from the model | [Disturbance rejection and robustness](Supercap-Disturbance-Rejection-and-Robustness) | Noise paths, sensitivity, and ADC uncertainty |
| When to take measurements | [Sensing implementation](Supercap-Sensing-Implementation) | PWM events, sampling points, and update delay |
| How measurements and predictions fit together | [Kalman filtering](Supercap-Kalman-Filtering) | A discrete-time state model for estimation |
| How the controller fits on the microcontroller | [MSPM0 implementation](Supercap-MSPM0-Implementation) | Peripherals, data flow, and the cycle budget |

For a first pass, read them in that order. If you are working on one part of the board or firmware, start with that row and follow the previous-section links when you need the model behind it.

Each topic links to the original slide. The [50-slide checklist](Supercap-Slide-Checklist) records where the content landed, BaRho80’s corrections, and the remaining WIP items.

[View slide 1](./assets/power-stage-modeling/slide-01.png)

<a name="slide-02"></a>

## PLECS toy model

This screenshot shows the toy model as it looked when the slides were made. Open [Power Stage Simulation - Toy Model.plecs](https://github.com/ut-ras/rm_electrical-supercap_v2/blob/878771c1db8d96f51e0c3c5127372fb73e3c168b/Sims_and_Design/Circuit%20Simulations/Power%20Stage%20Simulation%20-%20Toy%20Model.plecs) in PLECS. Ask the current Supercap lead(s) if you get stuck on part of the model.

[![Original PLECS screenshot comparing feed-forward PI control and PI-squared control](./assets/power-stage-modeling/toy-model.png)](./assets/power-stage-modeling/toy-model.png)

[View slide 2](./assets/power-stage-modeling/slide-02.png)

<a name="slide-03"></a>

## What to know first

The deck assumes some familiarity with SRA calculations, ideal transformer models, Laplace transforms, transfer functions, and closed-loop systems. Be comfortable with KVL, KCL, algebra, and differential and integral calculus.

[View slide 3](./assets/power-stage-modeling/slide-03.png)
