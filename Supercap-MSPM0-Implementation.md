# MSPM0 implementation

[Back to the power-stage notes](Supercap-Power-Stage-Modeling) · [Previous section](Supercap-Kalman-Filtering)

<a name="slide-43"></a>

## Section 6

This is where the model, controller, measurements, and state estimates meet the microcontroller. Follow the ADC readings through the filter and control blocks to the PWM outputs, then compare the work in one cycle with the estimated clock budget.

These slides record the implementation plan and its open work. DMA is still a possibility, some cycle estimates have question marks, and the call graph remains WIP. Use the diagrams alongside the earlier sampling discussion when checking whether the measurements and calculations fit before the next update.

[View slide 43](./assets/power-stage-modeling/slide-43.png)

<a name="slide-44"></a>

## Peripherals

| Peripheral | What the slide uses it for |
| --- | --- |
| Advanced timer TIMA0 | Two capture groups, two complementary PWM pairs, shadow register loading, and pub-sub |
| ADC | Hardware averaging, two ADCs with two channels each |
| Events Handler | Timer-triggered ADC sampling |
| MathACL | Division, squaring, and square roots |
| DMA (possible) | Pipe ADC output to ACL, then ACL output to the PWM module |

[View slide 44](./assets/power-stage-modeling/slide-44.png)

<a name="slide-45"></a>

## Data flow

**WIP — ADC routing.** BaRho80 confirmed that the routing is still being worked out. The table and diagram keep the channel assignments **as drawn on the slide**. These assignments are provisional.

The diagram shows the four ADC inputs going through the Kalman filter, followed by the PI and feed-forward steps.

| ADC input | Signal label on ADC side | Filter output shown |
| --- | --- | --- |
| `ADC0_2` | $i_{sc}(t)$ | $i_{bat}(t)$ |
| `ADC0_3` | $i_g(t)$ | $i_{RL}(t)$ |
| `ADC1_1` | $v_{sc}(t)$ | $v_g(t)$ |
| `ADC1_2` | $v_{bat}(t)$ | $v_c(t)$ |

The currents go to the PI block $k_p+k_i/s$. The voltages go to ACL to compute $K_T(t)$ and $K_T(t)^2$. The feed-forward block maps $M_T(t)$ to $M(t)$, and the PWM driver maps $M(t)$ to $d_1(t)$ and $d_2(t)$. `TIMA0_C1` drives C1/C1N, and `TIMA0_C3` drives C3/C3N. The complementary outputs are marked $d_1'(t)$ and $d_2'(t)$.

[![Original MSPM0 data flow from the four ADC inputs through the filters, PI and ACL blocks to PWM](./assets/power-stage-modeling/slide-45.png)](./assets/power-stage-modeling/slide-45.png)

[View slide 45](./assets/power-stage-modeling/slide-45.png)

<a name="slide-46"></a>

## Work to do in one cycle

The slide budgets about 1,000 clock cycles if measurement happens at the start of each cycle.

1. Measure $V_g$ and $V_c$. Run them through the Kalman filter, then calculate $V_g$.
2. Calculate $K_T[n]=V_c/(2V_g)$, its square, and $i_{ref}=80\,\mathrm{W}/V_g$.
3. Measure $I_{bat}$ and $I_L$, then run them through the Kalman filter.
4. Calculate $i_e=i_{ref}-i_{bat}$ and use the PI output for $M_T[n]$.
5. Calculate $M[n]$ and apply the anti-windup checks. Output $M[n]$.

The PI step works with the current error. The inverse then converts its output into the bridge command. The last line lists the predicted-current and command bounds used for anti-windup in the slide.

$$
\begin{array}{l}
k_{p}i_{e}[n]+k_{i}\sum i_{e}[n] \\
M\left[n\right]=K_{T}+\sqrt{M_{T}[n]+K_{T}^{2}} \\
I_{L,predicted}<I_{sat},M\left[n\right]>0,M\left[n\right]<1/8
\end{array}
$$

[![Per-cycle task list next to the roughly 1,000-cycle measurement and update window](./assets/power-stage-modeling/slide-46.png)](./assets/power-stage-modeling/slide-46.png)

[View slide 46](./assets/power-stage-modeling/slide-46.png)

<a name="slide-47"></a>

## Cycle estimates

| Work | Clock cycles in the slides |
| --- | --- |
| ADC sampling | 224, with 5 extra for $V_g$ |
| Kalman filter | About 88 total. 16 for the state estimate, 32 for covariance, 8 for the updated state, and 32 for updated covariance. |
| $K_T$ estimate and square | 10 fast (8 for $K_T$, 2 for $K_T^2$) or 26 slow (8 plus 18). |
| $i_{ref}$ | 8 |
| $M[n]$ | 25. 2 to add the radicand, 21 for the square root, 2 for the final add. |
| Anti-windup | About 30? Mainly multiply-accumulate operations. |
| Calibration and input interpretation | About 30? CPU math with hard-coded values. |

[View slide 47](./assets/power-stage-modeling/slide-47.png)

<a name="slide-48"></a>

## Separate the current and voltage sampling times

Two sorts of noise matter here. Both bridges going high causes common-mode excitation at the grey circles and disturbs the supercap voltage reading. Two closely spaced half-bridge transitions at the white circles disturb the bulk-inductor current reading. The slide proposes taking current samples at the grey circles and voltage samples at the white circles.

[![Inverted timing diagram showing the grey and white sample points and PWM update](./assets/power-stage-modeling/slide-48.png)](./assets/power-stage-modeling/slide-48.png)

[View slide 48](./assets/power-stage-modeling/slide-48.png)

<a name="slide-49"></a>

## Timing diagram

**WIP.** BaRho80 asked to leave this timing sketch as it is for now.

The original sketch shows four lanes for PWM, ADC, CPU, and ACL. The dashed marker and arrows are retained in the image. The slide gives no numerical scale or names for the individual arrows.

[![Original PWM, ADC, CPU, and ACL timing sketch with inter-lane arrows](./assets/power-stage-modeling/slide-49.png)](./assets/power-stage-modeling/slide-49.png)

[View slide 49](./assets/power-stage-modeling/slide-49.png)

<a name="slide-50"></a>

## Call graph

**WIP.** The source slide has only the title and the WIP label.

[View slide 50](./assets/power-stage-modeling/slide-50.png)
