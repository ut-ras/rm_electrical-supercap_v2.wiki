# Basics of the converter

[Back to the power-stage notes](Supercap-Power-Stage-Modeling) · [Next section](Supercap-Reverse-Charging-and-Boost-Mode)

<a name="slide-04"></a>

## Section 1

The bridge changes the average voltage applied to the inductor and supercaps. We first replace the switching circuit with an averaged toy model, then use that model to connect the command to battery current. This is the model behind the feed-forward plus PI controller used later.

### Symbols used here

| Symbol | Meaning in this part of the deck |
| --- | --- |
| $V_g$ | Battery-side supply voltage |
| $V_c$ or $v_c(t)$ | Supercapacitor voltage |
| $I_{bat}(t)$ | Battery-side current, which the controller is trying to control |
| $I_{RL}(t)$ or $i(t)$ | Current in the inductor branch |
| $M(t)$ | Effective bridge conversion command, set by the two leg duties |
| $R$ or $R_{ESR}$ | Series resistance used in the model |
| $L$, $C$ | Inductance and supercapacitor capacitance |
| $M_T(t)$, $K_T$ | Quantities introduced during the linearization below |

The deck changes capitalization and subscripts between slides. The equations below keep the original notation. The [reverse-charging section](Supercap-Reverse-Charging-and-Boost-Mode) explains how current direction enters the model.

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

BaRho80 confirmed that the repeated $+V_g$ in the original bullet is a typo. The fourth state is $-V_g$, as shown in the table and diagram. The source image below retains the typo.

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

Multiplying by the bridge command removes the divisions by that command.

$$
M\left(t\right)^{2}\cdot V_{g}-M\left(t\right)\cdot V_{c}=R_{ESR}\cdot I_{bat}\left(t\right)+L\cdot \frac{d}{dt}I_{bat}(t)
$$

Define the new input so the voltage terms on the left can be written together.

$$
M_{T}\left(t\right)=M\left(t\right)^{2}-M\left(t\right)\cdot \frac{V_{c}}{V_{g}}
$$

Completing the square gives a form that we can invert later.

$$
M_{T}\left(t\right)=\left(M\left(t\right)-\frac{V_{c}}{2V_{g}}\right)^{2}-\left(\frac{V_{c}}{2V_{g}}\right)^{2}
$$

The voltage-dependent offset is called $K_T$. This is where capacitor voltage enters the transformation.

$$
M_{T}\left(t\right)=\left(M\left(t\right)-K_{T}\right)^{2}-K_{T}^{2},K_{T}=\frac{V_{c}}{2V_{g}}
$$

The left side is now $V_g M_T(t)$. With $M_T$ as the input, the rest is linear in battery current. Move to the $s$-domain to get the transfer function.

With that definition, the RL equation has the new input on the left.

$$
V_{g}\cdot M_{T}(t)=R_{ESR}\cdot I_{bat}\left(t\right)+L\cdot \frac{d}{dt}I_{bat}(t)
$$

Move to the Laplace domain, where the current derivative becomes the $sL$ term.

$$
V_{g}\cdot M_{T}\left(s\right)=R_{ESR}\cdot I_{bat}\left(s\right)+sL\cdot I_{bat}(s)
$$

The transfer function relates the transformed command to battery current.

$$
G_{I_{bat},M_{T}}\left(s\right)=\frac{V_{g}}{sL+R}
$$

[View slide 10](./assets/power-stage-modeling/slide-10.png)

<a name="slide-11"></a>

## Feed-forward plus PI

Solve the completed-square expression for $M(t)$ and use the plus branch. The slide says the minus branch gives identical behavior and leaves the proof as an exercise. Treat the linearization and physical circuit together as the plant.

Start from the completed-square form.

$$
M_{T}\left(t\right)=\left(M\left(t\right)-K_{T}\right)^{2}-K_{T}^{2},K_{T}=\frac{V_{c}}{2V_{g}}
$$

The inverse tells us how to turn a controller output back into a bridge command.

$$
M\left(t\right)=K_{T}\pm \sqrt{M_{T}\left(t\right)+K_{T}^{2}}
$$

The diagram labels the controller input to the combined model this way.

$$
u(t)\Leftrightarrow M_{T}(s)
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

Multiplying by the command leaves a current integral for the capacitor term.

$$
M\left(t\right)^{2}\cdot V_{g}=R_{ESR}\cdot I_{bat}\left(t\right)+L\cdot \frac{d}{dt}I_{bat}\left(t\right)+\frac{1}{C}\int I_{bat}\left(t\right)dt
$$

Define the transformed command and its inverse.

$$
M_{T}\left(t\right)=M\left(t\right)^{2}, M\left(t\right)= \pm \sqrt{M_{T}\left(t\right)}
$$

Use the new command in the RLC equation.

$$
V_{g}\cdot M_{T}(t)=R_{ESR}\cdot I_{bat}\left(t\right)+L\cdot \frac{d}{dt}I_{bat}(t)+\frac{1}{C}\int I_{bat}\left(t\right)dt
$$

Move the derivative and integral into the Laplace domain.

$$
V_{g}\cdot M_{T}\left(s\right)=R_{ESR}\cdot I_{bat}\left(s\right)+sL\cdot I_{bat}\left(s\right)+\frac{1}{sC}\cdot I_{bat}\left(s\right)
$$

This gives the proposed command-to-current transfer function.

$$
G_{I_{bat},M_{T}}\left(s\right)=\frac{sV_{g}C}{s^{2}LC+sRC+1}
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
