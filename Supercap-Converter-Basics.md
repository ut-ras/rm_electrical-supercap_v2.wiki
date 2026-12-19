# Basics of the converter

[Back to the power-stage notes](Supercap-Power-Stage-Modeling) · [Next section](Supercap-Reverse-Charging-and-Boost-Mode)

<a name="slide-04"></a>

## Section 1

Start with the four-switch bridge. The rest of this section builds the toy model and compares the two control approaches.

[View slide 4](./assets/power-stage-modeling/slide-04.png)

<a name="slide-05"></a>

## H-bridge topology

The converter has four switches in two half-bridges. It is the full-bridge analogue of a buck converter. Here are the voltages across the switched nodes, using the polarity marked in the diagram.

| Half-bridge 1 | Half-bridge 2 | Voltage |
| --- | --- | --- |
| High | Low | $+V_g$ |
| High | High | $0$ |
| Low | Low | $0$ |
| Low | High | $-V_g$ |

**Check the source wording.** The bullet repeats $+V_g$ as the third option. The bottom-right drawing labels that fourth state $-V_g$, as shown in the table.

[![H-bridge converter and the four switch states, with the polarity of each voltage marked](./assets/power-stage-modeling/slide-05.png)](./assets/power-stage-modeling/slide-05.png)

[View slide 5](./assets/power-stage-modeling/slide-05.png)

<a name="slide-06"></a>

## Duty-cycle control

The two half-bridges are independent. When both are high or both are low, the voltage across the switch nodes is zero. Duty ratios below 2.5% or above 97.5% are risky because the MOSFETs need time to turn on and off.

The bridge gives us finer control. The first leg uses $0.5+d_{\mathrm{off}}(t)$, the second uses $0.5-d_{\mathrm{off}}(t)$, and the inductive tank sees $M(t)=2d_{\mathrm{off}}(t)$.

[![Scope timing for both half-bridges, with duty offsets on either side of the 50 percent point](./assets/power-stage-modeling/slide-06.png)](./assets/power-stage-modeling/slide-06.png)

[View slide 6](./assets/power-stage-modeling/slide-06.png)

<a name="slide-07"></a>

## Transformer equivalent

Use SRA to write KCL- and KVL-like equations. Put them into loops and use an ideal transformer with ratio $1:M(t)$. The voltage/current-source version shows $M(t)V_g$ on the right and $M(t)I(t)$ on the left. We use the transformer model to reflect values between the two sides.

The slide also embeds a handout called **06_Ideal Transformer Modeling.pdf**. Open it from slide 7 in the original PowerPoint.

[![Ideal transformer and equivalent controlled sources, with the original transformer handout icon](./assets/power-stage-modeling/slide-07.png)](./assets/power-stage-modeling/slide-07.png)

[View slide 7](./assets/power-stage-modeling/slide-07.png)

<a name="slide-08"></a>

## Capacitor feed-forward correction

Split the right-side voltage source into $V_c(t)$ and the remaining voltage across the RL branch, $M(t)V_g-V_c$. Current is conserved. Since $V_c(t)$ changes slowly, treat it as constant here and focus on the RL branch. Reflect the new source across the transformer by dividing by $M(t)$, which gives $V_g-V_c/M(t)$ on the left.

[![Separated capacitor voltage and the isolated RL branch, including the reflected source](./assets/power-stage-modeling/slide-08.png)](./assets/power-stage-modeling/slide-08.png)

[View slide 8](./assets/power-stage-modeling/slide-08.png)

<a name="slide-09"></a>

## Battery-current reflection

Scale the battery current by the turns ratio, so $I_{RL}(t)=I_{bat}(t)/M(t)$. The resulting KVL equation is:

$$
M\left(t\right)\cdot V_{g}-V_{c}=\frac{R_{ESR}}{M\left(t\right)}\cdot I_{bat}\left(t\right)+\frac{L}{M\left(t\right)}\cdot \frac{d}{dt}I_{bat}(t)
$$

The product-rule term $dM(t)/dt$ in $dI_{RL}(t)/dt$ is dropped here. The slide says another pair of reflections could account for it and treats it as negligible for this part of the derivation.

[![Completed RL toy model with the reflected battery current](./assets/power-stage-modeling/slide-09.png)](./assets/power-stage-modeling/slide-09.png)

[View slide 9](./assets/power-stage-modeling/slide-09.png)

<a name="slide-10"></a>

## Linearizing the RL model

Multiply the KVL equation by $M(t)$. Put the quadratic part into $M_T(t)$, then complete the square.

$$
\begin{array}{l}
M\left(t\right)^{2}\cdot V_{g}-M\left(t\right)\cdot V_{c}=R_{ESR}\cdot I_{bat}\left(t\right)+L\cdot \frac{d}{dt}I_{bat}(t) \\
M_{T}\left(t\right)=M\left(t\right)^{2}-M\left(t\right)\cdot \frac{V_{c}}{V_{g}} \\
M_{T}\left(t\right)=\left(M\left(t\right)-\frac{V_{c}}{2V_{g}}\right)^{2}-\left(\frac{V_{c}}{2V_{g}}\right)^{2} \\
M_{T}\left(t\right)=\left(M\left(t\right)-K_{T}\right)^{2}-K_{T}^{2},K_{T}=\frac{V_{c}}{2V_{g}}
\end{array}
$$

The left side is now $V_g M_T(t)$. With $M_T$ as the input, the rest is linear in battery current. Move to the $s$-domain to get the transfer function.

$$
\begin{array}{l}
V_{g}\cdot M_{T}(t)=R_{ESR}\cdot I_{bat}\left(t\right)+L\cdot \frac{d}{dt}I_{bat}(t) \\
V_{g}\cdot M_{T}\left(s\right)=R_{ESR}\cdot I_{bat}\left(s\right)+sL\cdot I_{bat}(s) \\
G_{I_{bat},M_{T}}\left(s\right)=\frac{V_{g}}{sL+R}
\end{array}
$$

[View slide 10](./assets/power-stage-modeling/slide-10.png)

<a name="slide-11"></a>

## Feed-forward plus PI

Solve the completed-square expression for $M(t)$ and use the plus branch. The slide says the minus branch gives identical behavior and leaves the proof as an exercise. Treat the linearization and physical circuit together as the plant.

$$
\begin{array}{l}
M_{T}\left(t\right)=\left(M\left(t\right)-K_{T}\right)^{2}-K_{T}^{2},K_{T}=\frac{V_{c}}{2V_{g}} \\
M\left(t\right)=K_{T}\pm \sqrt{M_{T}\left(t\right)+K_{T}^{2}} \\
u(t)\Leftrightarrow M_{T}(s)
\end{array}
$$

$$
I_{bat}(s)=G_{I_{bat},M_T}(s)M_T(s)=\frac{V_g}{sL+R}M_T(s)
$$

[![FF+PI linearization block, converter circuit, and input-to-battery-current relation](./assets/power-stage-modeling/slide-11.png)](./assets/power-stage-modeling/slide-11.png)

[View slide 11](./assets/power-stage-modeling/slide-11.png)

<a name="slide-12"></a>

## Alternative PI² design

Keep the capacitor in the RLC branch and reflect battery current to the right side again. The auxiliary-variable trick can be used earlier, without splitting the voltage source. The slide writes this KVL equation with the same calculus caveat as before.

$$
M\left(t\right)\cdot V_{g}=\frac{R_{ESR}}{M\left(t\right)}\cdot I_{bat}\left(t\right)+\frac{L}{M\left(t\right)}\cdot \frac{d}{dt}I_{bat}\left(t\right)+\frac{1}{C\cdot M(t)}\int I_{bat}\left(t\right)dt
$$

[![RLC branch and complete toy model for the PI-squared alternative](./assets/power-stage-modeling/slide-12.png)](./assets/power-stage-modeling/slide-12.png)

[View slide 12](./assets/power-stage-modeling/slide-12.png)

<a name="slide-13"></a>

## PI² linearization

Start with the KVL equation above and multiply by $M(t)$. This time $M_T(t)$ is just $M(t)^2$, so there is no square to complete. The proposed transformation and the circuit are treated as one linear system. Notice the factor of $s$ in the numerator of the resulting transfer function.

$$
\begin{array}{l}
M\left(t\right)^{2}\cdot V_{g}=R_{ESR}\cdot I_{bat}\left(t\right)+L\cdot \frac{d}{dt}I_{bat}\left(t\right)+\frac{1}{C}\int I_{bat}\left(t\right)dt \\
M_{T}\left(t\right)=M\left(t\right)^{2}, M\left(t\right)= \pm \sqrt{M_{T}\left(t\right)} \\
V_{g}\cdot M_{T}(t)=R_{ESR}\cdot I_{bat}\left(t\right)+L\cdot \frac{d}{dt}I_{bat}(t)+\frac{1}{C}\int I_{bat}\left(t\right)dt \\
V_{g}\cdot M_{T}\left(s\right)=R_{ESR}\cdot I_{bat}\left(s\right)+sL\cdot I_{bat}\left(s\right)+\frac{1}{sC}\cdot I_{bat}\left(s\right) \\
G_{I_{bat},M_{T}}\left(s\right)=\frac{sV_{g}C}{s^{2}LC+sRC+1}
\end{array}
$$

The approximation in the capacitor integral is tested in the next two slides.

[View slide 13](./assets/power-stage-modeling/slide-13.png)

<a name="slide-14"></a>

## Time-domain comparison

This is the 3.75 A step response for $0<t<100\,\mathrm{s}$. Green is FF+PI and red is PI². In the top plot the green FF+PI trace overlaps the constant target current.

[![Annotated 100-second comparison with the target current, FF+PI, and PI-squared traces](./assets/power-stage-modeling/slide-14.png)](./assets/power-stage-modeling/slide-14.png)

[Open the original plot at full resolution](./assets/power-stage-modeling/ff-pi-comparison.png).

[View slide 14](./assets/power-stage-modeling/slide-14.png)

<a name="slide-15"></a>

## Why PI² missed the target

The PI² derivation used the following equality as an approximation.

$$
\frac{1}{C}\int \frac{I_{bat}(t)}{M(t)}dt=\frac{1}{C\cdot M(t)}\int I_{bat}(t)dt
$$

Since $M(t)$ varies with time, pulling it outside the integral is not valid in general. This term is the capacitor voltage that FF+PI handles with feed-forward. The deck sticks with FF+PI and asks for a better model if someone wants to try PI² again.

[![Original three traces used to compare FF plus PI and PI-squared in the toy model](./assets/power-stage-modeling/ff-pi-comparison.png)](./assets/power-stage-modeling/ff-pi-comparison.png)

[View slide 15](./assets/power-stage-modeling/slide-15.png)

<a name="slide-16"></a>

## What the feed-forward term cancels

Feed-forward is one way to reject a disturbance. Here we measure capacitor voltage directly and subtract it. Inductor current is the through-variable for the whole RLC branch. Cancelling it the same way would give a controlled current of zero.

[View slide 16](./assets/power-stage-modeling/slide-16.png)
