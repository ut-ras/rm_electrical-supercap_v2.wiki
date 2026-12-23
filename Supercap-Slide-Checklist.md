# Slide checklist

[Back to the power-stage notes](Supercap-Power-Stage-Modeling)

This maps all 50 source slides to the wiki. BaRho80’s answers resolve the flagged questions on slides 5, 21, 22, 28, 31, and 42. The original images retain their original labels and typos. ADC routing on slide 45 and the timing and call-graph work on slides 49–50 remain WIP.

| Slide | Where it landed | What was checked or flagged |
| --- | --- | --- |
| 1 | [About the slides](Supercap-Power-Stage-Modeling#slide-01) | Title, Egan Wang’s lead credit and UT EID, and all three contributors. The PowerPoint link is pinned to the source commit. |
| 2 | [PLECS toy model](Supercap-Power-Stage-Modeling#slide-02) | Toy-model introduction and model path. The original PLECS screenshot is embedded. |
| 3 | [What to know first](Supercap-Power-Stage-Modeling#slide-03) | SRA, ideal transformers, Laplace transforms, transfer functions and closed loops, KVL/KCL, algebra, and calculus. |
| 4 | [Section 1](Supercap-Converter-Basics#slide-04) | Section 1 divider. The source image retains the original aside. |
| 5 | [H-bridge topology](Supercap-Converter-Basics#slide-05) | Resolved by BaRho80. The fourth switch state is −Vg. The wiki table is correct; the repeated +Vg in the original slide is a typo. |
| 6 | [Duty-cycle control](Supercap-Converter-Basics#slide-06) | Independent half-bridges, 2.5% and 97.5% limits, symmetric duty offsets, M(t), and the scope timing diagram. |
| 7 | [Transformer equivalent](Supercap-Converter-Basics#slide-07) | Ideal transformer and source-equivalent schematics. The embedded 06_Ideal Transformer Modeling.pdf stays in the source PowerPoint. The wiki shows the icon and tells readers where to open it. |
| 8 | [Capacitor feed-forward correction](Supercap-Converter-Basics#slide-08) | Capacitor feed-forward, the slow-voltage assumption, and both diagrams for isolating the RL branch. |
| 9 | [Battery-current reflection](Supercap-Converter-Basics#slide-09) | Reflected battery current and KVL. The dropped dM(t)/dt term is called out as a source assumption. |
| 10 | [Linearizing the RL model](Supercap-Converter-Basics#slide-10) | Full linearization, from multiplying by M(t) through the completed square and s-domain transfer function. |
| 11 | [Feed-forward plus PI](Supercap-Converter-Basics#slide-11) | FF+PI plus-root choice, minus-root exercise, and original circuit/linearization diagram. |
| 12 | [Alternative PI² design](Supercap-Converter-Basics#slide-12) | PI² RLC version, its KVL expression and retained calculus caveat, with the two original circuit diagrams. |
| 13 | [PI² linearization](Supercap-Converter-Basics#slide-13) | PI² KVL, M_T definition, s-domain form, and transfer function including the numerator s. |
| 14 | [Time-domain comparison](Supercap-Converter-Basics#slide-14) | 3.75 A step response over 0–100 s, with plotted FF+PI, PI², and target traces. The annotated slide and uncropped original plot are available. |
| 15 | [Why PI² missed the target](Supercap-Converter-Basics#slide-15) | Source’s rejected move of M(t) outside the integral, the reason, and the decision to use FF+PI. Original plot repeated for context. |
| 16 | [What the feed-forward term cancels](Supercap-Converter-Basics#slide-16) | Why capacitor voltage is subtracted and why cancelling inductor current would give zero controlled current. |
| 17 | [Section 2](Supercap-Reverse-Charging-and-Boost-Mode#slide-17) | Section 2 divider and transition into the reverse-current tests. |
| 18 | [Battery, load, and converter](Supercap-Reverse-Charging-and-Boost-Mode#slide-18) | Battery, converter, and load schematic and KCL explanation for the shared nodes. |
| 19 | [Limit from the inverse transformation](Supercap-Reverse-Charging-and-Boost-Mode#slide-19) | Inverse square-root domain, negative battery current, and the two sign combinations, next to the RL diagram. |
| 20 | [Which sign combination works](Supercap-Reverse-Charging-and-Boost-Mode#slide-20) | Switch-state and RL diagrams explaining which of the two cases can reverse-charge. |
| 21 | [Maximum reverse current at steady state](Supercap-Reverse-Charging-and-Boost-Mode#slide-21) | Resolved by BaRho80. The positive maximum is the magnitude of reverse current. The wiki uses K_T in place of K and retains the negative-current convention for reverse charging. |
| 22 | [First time-domain test](Supercap-Reverse-Charging-and-Boost-Mode#slide-22) | Resolved by BaRho80. Intended duration was nominally 100 seconds, but the simulation blows up and terminates prematurely. The original plots are retained. |
| 23 | [State-space model](Supercap-Reverse-Charging-and-Boost-Mode#slide-23) | KVL and KCL equations, state vector, battery-current output, and the two state-space PLECS diagrams. |
| 24 | [New time-domain simulation](Supercap-Reverse-Charging-and-Boost-Mode#slide-24) | Original new 0–100 plot with all three labelled channels. |
| 25 | [Resistance and inductor notes](Supercap-Reverse-Charging-and-Boost-Mode#slide-25) | March 28, 2026 estimate and April 1, 2026 model and winding update, in that order. Retains 83 mΩ, roughly 1.2 A, 120 kHz, and the measured 4 mΩ. |
| 26 | [Section 3](Supercap-Disturbance-Rejection-and-Robustness#slide-26) | Section 3 divider. |
| 27 | [Where the model can be off](Supercap-Disturbance-Rejection-and-Robustness#slide-27) | Average-current measurement limitations, ripple/noise diagram, equivalent resistance, temperature effects, and 100 kHz LCR-meter limitation. |
| 28 | [Noise in the feedback loop](Supercap-Disturbance-Rejection-and-Robustness#slide-28) | Resolved by BaRho80. D(s) denotes the PI controller. The wiki defines E_round(s) for rounding error. The original image retains the duplicated D(s). |
| 29 | [Noise in the full model](Supercap-Disturbance-Rejection-and-Robustness#slide-29) | Full nonlinear injection diagram and sensor-noise transfer function. The expression keeps the source’s displayed sign. |
| 30 | [Sensitivity](Supercap-Disturbance-Rejection-and-Robustness#slide-30) | All three sensitivity forms and scope of their use. |
| 31 | [Sensitivity and error values used in the slides](Supercap-Disturbance-Rejection-and-Robustness#slide-31) | Resolved by BaRho80. L is 28.306 µH. The wiki equation is corrected; the original image still shows µF. |
| 32 | [Sensor white noise](Supercap-Disturbance-Rejection-and-Robustness#slide-32) | Count uncertainty, conversion using sensor gain, and all four numeric ADC noise estimates with units. |
| 33 | [Section 4](Supercap-Sensing-Implementation#slide-33) | Section 4 divider. |
| 34 | [ADC and PWM timer events](Supercap-Sensing-Implementation#slide-34) | Carrier, compare value, and all four PWM timer event types in the shape-based diagram. |
| 35 | [Timing the two half-bridges](Supercap-Sensing-Implementation#slide-35) | Scope trace, both-bridge state names, and the up-down timer sequence. |
| 36 | [First idea for sampling current](Supercap-Sensing-Implementation#slide-36) | First choice of sample timing and the instantaneous versus average inductor-current traces. |
| 37 | [What changes at low conversion ratio](Supercap-Sensing-Implementation#slide-37) | Low-ratio 12.5 ns scenario and the case for measuring at zero instead. |
| 38 | [Update delay with sampling at zero](Supercap-Sensing-Implementation#slide-38) | Original shadow-load register label, one-cycle wait, and timing figure. |
| 39 | [Invert the timer](Supercap-Sensing-Implementation#slide-39) | Inverted timer, half-cycle-earlier update, and the half-cycle computation limit. |
| 40 | [Section 5](Supercap-Kalman-Filtering#slide-40) | Section 5 divider. |
| 41 | [Sensing versus dead reckoning](Supercap-Kalman-Filtering#slide-41) | Continuous-time model, Euler state estimate, both sensor estimates, and the two error descriptions as stated. |
| 42 | [Discrete-time state-space equation](Supercap-Kalman-Filtering#slide-42) | Resolved by BaRho80. Every term in the part multiplied by T_s uses [n], including i[n] in the second row. The preceding state remains [n−1]. The image retains its original i(t) typo. |
| 43 | [Section 6](Supercap-MSPM0-Implementation#slide-43) | Section 6 divider. |
| 44 | [Peripherals](Supercap-MSPM0-Implementation#slide-44) | TIMA0, ADC, Events Handler, MathACL, and potential DMA use. |
| 45 | [Data flow](Supercap-MSPM0-Implementation#slide-45) | WIP, confirmed by BaRho80. ADC channel assignments remain as drawn and are provisional. |
| 46 | [Work to do in one cycle](Supercap-MSPM0-Implementation#slide-46) | Rough 1,000-cycle to-do list, reference power, PI sum, inverse, bounds, and timing diagram. |
| 47 | [Cycle estimates](Supercap-MSPM0-Implementation#slide-47) | Cycle-budget values and fast/slow splits. Question marks on the two rough estimates are retained. |
| 48 | [Separate the current and voltage sampling times](Supercap-MSPM0-Implementation#slide-48) | Separate voltage and current sample windows, with the original grey and white circles. |
| 49 | [Timing diagram](Supercap-MSPM0-Implementation#slide-49) | WIP, confirmed by BaRho80. Timing diagram and technical content retained as requested. |
| 50 | [Call graph](Supercap-MSPM0-Implementation#slide-50) | WIP. Call graph title and label retained as requested by BaRho80. |
