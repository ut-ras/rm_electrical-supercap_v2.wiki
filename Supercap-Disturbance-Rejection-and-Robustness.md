# Disturbance rejection and robustness

[Back to the power-stage notes](Supercap-Power-Stage-Modeling) · [Previous section](Supercap-Reverse-Charging-and-Boost-Mode) · [Next section](Supercap-Sensing-Implementation)

<a name="slide-26"></a>

## Section 3

The controller so far uses an idealized model. On the board, current samples include ripple and noise, and the resistance changes with the parts and their temperature. This section follows those differences through the feedback loop and looks at how sensitive the result is to the model values.

The ADC noise estimates at the end lead into the next two sections. Sensing implementation asks when to sample, and Kalman filtering asks how to combine those readings with the model.

[View slide 26](./assets/power-stage-modeling/slide-26.png)

<a name="slide-27"></a>

## Where the model can be off

- **Average inductor current.** The current has ripple and noise at the switching transitions. A sample halfway between transitions can give a good estimate of $\langle i_L(t)\rangle$. During soft start the transitions can be very close together, and the AC component makes the simplified sampling picture less reliable. See the [sensing section](Supercap-Sensing-Implementation).
- **Resistance.** MOSFET on-resistance depends on gate voltage, trace resistance $R_{board}$ is hard to measure, and inductor resistance depends on frequency through skin effect. All of these depend on temperature. The solar lab LCR meter only measures impedance at 100 kHz, so the inductor measurement may differ at the operating frequency.

The slide gives this first-order resistance, with $R_{board}$ shown as an optional addition.

$$
R_{eq}=2\cdot R_{on}+R_{L}+\frac{R_{C}}{4}
$$

[![Inductor ripple, transition noise, and annotations on the equivalent resistance estimate](./assets/power-stage-modeling/slide-27.png)](./assets/power-stage-modeling/slide-27.png)

[View slide 27](./assets/power-stage-modeling/slide-27.png)

<a name="slide-28"></a>

## Noise in the feedback loop

The linear block diagram shows control disturbance $W(s)$, sensor noise $N(s)$, and rounding error, which we call $E_{round}(s)$ here. Simplify it to unity feedback by rolling rounding error into the sensor noise. The controller sees the sum of the plant output $Y(s)$ and the scaled noise $N(s)H(s)$.

Use $D(s)$ for the PI controller and $E_{round}(s)$ for rounding error. BaRho80 confirmed that the repeated $D(s)$ was unintentional. The original diagram below keeps that repeated label.

[![Original disturbance block diagram and its unity-feedback simplification](./assets/power-stage-modeling/slide-28.png)](./assets/power-stage-modeling/slide-28.png)

[View slide 28](./assets/power-stage-modeling/slide-28.png)

<a name="slide-29"></a>

## Noise in the full model

The control disturbance $w(t)$ enters the nonlinear command $M(t)$ after the $M_T(t)$-to-$M(t)$ transformation. The slide says its effect cannot be analyzed with the usual linear tools. The sensor-noise transfer function is written as shown below, with the sign shown on the slide.

$$
\frac{I_{bat}(s)}{N(s)}=H\left(s\right)\cdot \frac{D\left(s\right)G_{iM_{T}}(s)}{1+D\left(s\right)G_{iM_{T}}(s)}
$$

[![Full unity-feedback model with the nonlinear injection point and sensor-noise path](./assets/power-stage-modeling/slide-29.png)](./assets/power-stage-modeling/slide-29.png)

[View slide 29](./assets/power-stage-modeling/slide-29.png)

<a name="slide-30"></a>

## Sensitivity

Sensitivity compares the fractional change in the output behavior $T$ with the fractional change in a plant or parameter $G$. It can be applied to the entire plant $G(s)$ or to one parameter in the closed loop. The deck uses the derivative form to evaluate robustness and calls out numerical problems from small differences of large numbers or dividing by small numbers.

$$
\begin{array}{l}
S_{G}^{T}=\frac{\frac{\Delta T}{T}}{\frac{\Delta G}{G}} \\
S_{G}^{T}=\frac{\Delta T}{\Delta G}\cdot \frac{G}{T} \\
S_{G}^{T}=\frac{dT}{dG}\cdot \frac{G}{T}
\end{array}
$$

[View slide 30](./assets/power-stage-modeling/slide-30.png)

<a name="slide-31"></a>

## Sensitivity and error values used in the slides

The first three expressions describe sensitivity to battery voltage, resistance, and inductance. The next three are the corresponding error terms labelled $E$ in the slide.

$$
\begin{array}{l}
S_{V_{g}}^{T}=\frac{sL+R}{sL+R+DV_{g}} \\
S_{R}^{T}=\frac{R}{sL+R+DV_{g}} \\
S_{L}^{T}=\frac{sL}{sL+R+DV_{g}} \\
E_{V_{g}}=\frac{R}{K_{i}V_{g}} \\
E_{R}=\frac{R}{K_{i}V_{g}} \\
E_{L}=0
\end{array}
$$

The listed inputs and error results are:

$$
\begin{array}{l}
R=0.08233\Omega \\
V_{g}=24V \\
L=28.306\mu H \\
K_{p}=2.13422 \\
K_{i}=6207.54 \\
E_{V_{g}}=0.55262\cdot 10^{-6} \\
E_{R}=0.55262\cdot 10^{-6} \\
E_{L}=0
\end{array}
$$

BaRho80 confirmed that $L=28.306\,\mu\mathrm{H}$. The wiki equation uses the corrected unit. The original slide image below still shows µF.

[![Original sensitivity equations, listed component values, and error estimates including the printed unit for L](./assets/power-stage-modeling/slide-31.png)](./assets/power-stage-modeling/slide-31.png)

[View slide 31](./assets/power-stage-modeling/slide-31.png)

<a name="slide-32"></a>

## Sensor white noise

The measured standard deviation of the MSPM0-G3507 12-bit ADC error was 14 counts in decimal. The slide uses $3.3/4095$ and the sensor gain to convert that to noise in the reading.

$$
SD_{E_{\mathit{reading}}} = \frac{1}{gain_{\mathit{sensor}}}\cdot\frac{3.3}{4095}\cdot 14
$$

$$
\begin{array}{l}
SD_{E_{i, Inductor}}=\frac{1000 A}{ 45 V}\cdot \frac{3.3 V}{4095}\cdot 14=0.251 A \\
SD_{E_{i, Battery}}=\frac{1000 A}{132 V}\cdot \frac{3.3 V}{4095}\cdot 14=0.0855 A \\
SD_{E_{v,Capacitor}}=\frac{10 V}{11 V}\cdot \frac{3.3V}{4095}\cdot 14=0.0103 V \\
SD_{E_{v,Battery}}=\frac{8 V}{1 V}\cdot \frac{3.3 V}{4095}\cdot 14=0.0903 V
\end{array}
$$

The four estimates are for inductor current, battery current, capacitor voltage, and battery voltage, in that order.

[View slide 32](./assets/power-stage-modeling/slide-32.png)
