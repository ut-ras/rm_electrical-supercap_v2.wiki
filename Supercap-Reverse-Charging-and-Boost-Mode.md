# Reverse charging and boost mode

[Back to the power-stage notes](Supercap-Power-Stage-Modeling) · [Previous section](Supercap-Converter-Basics) · [Next section](Supercap-Disturbance-Rejection-and-Robustness)

<a name="slide-17"></a>

## Section 2

The first section found a way to control battery current. Here we ask whether that same controller can move smoothly between storing energy in the supercaps and returning it to the battery/load connection. We check the current signs and the inverse transformation’s limit, then move to the state-space model.

Current direction matters throughout this section. The slides use negative battery current for current flowing into the battery, and relate battery current to inductor current through $M(t)$. Keep both signs in view when reading the diagrams. The [maximum on slide 21](Supercap-Reverse-Charging-and-Boost-Mode#slide-21) is a positive magnitude. Battery current during reverse charging is negative under the convention used here.

[View slide 17](./assets/power-stage-modeling/slide-17.png)

<a name="slide-18"></a>

## Battery, load, and converter

The battery and converter act as parallel sources at the load. Use KCL at their shared nodes to divide the current. Forward charging stores excess energy and reverse charging releases it. The current controller needs to move between the two smoothly.

[![Parallel battery, load, and converter connections in the basic full-system model](./assets/power-stage-modeling/slide-18.png)](./assets/power-stage-modeling/slide-18.png)

[View slide 18](./assets/power-stage-modeling/slide-18.png)

<a name="slide-19"></a>

## Limit from the inverse transformation

The square root in the inverse gives a lower bound on $M_T(t)$. Below $-K_T^2$, $M(t)$ is no longer real. At the minimum $M_T$, $M(t)=K_T$, which is above the minimum realizable $M(t)$.

$$
M\left(t\right)=K_{T}\pm \sqrt{M_{T}\left(t\right)+K_{T}^{2}}
$$

Negative battery current means current flows into the battery. The relation below gives two sign combinations to check: negative inductor current with positive $M$, or positive inductor current with negative $M$.

$$
\begin{array}{l}
I_{bat}\left(t\right)=I_{L}\left(t\right)\cdot M(t)<0 \\
I_{L}\left(t\right)<0, M\left(t\right)>0 \\
I_{L}\left(t\right)>0, M\left(t\right)<0
\end{array}
$$

[![Isolated RL branch showing the possible sources of negative battery current](./assets/power-stage-modeling/slide-19.png)](./assets/power-stage-modeling/slide-19.png)

[View slide 19](./assets/power-stage-modeling/slide-19.png)

<a name="slide-20"></a>

## Which sign combination works

- With $M(t)<0$, the bridge goes into its $-V_g$ regime. Current out of the capacitor makes $I_L(t)<0$, so $I_{bat}(t)>0$. This case does not reverse-charge the battery.
- With $M(t)>0$, steady negative inductor current requires $M(t)V_g-V_c<0$. Then $I_{bat}(t)<0$ and reverse charging is possible.

[![Switch-state and isolated-RL diagrams for the two reverse-current cases](./assets/power-stage-modeling/slide-20.png)](./assets/power-stage-modeling/slide-20.png)

[View slide 20](./assets/power-stage-modeling/slide-20.png)

<a name="slide-21"></a>

## Maximum reverse current at steady state

Approximate the inductor impedance as zero. The negative voltage across the RL resistance gives negative current, which is reflected across the ideal transformer. The slide writes the current and its maximum reverse-current calculation as follows.

$$
\begin{array}{l}
I_{bat}\left(t\right)=\frac{V_{G}\cdot M\left(t\right)^{2}-V_{C}\cdot M(t)}{R} \\
I_{bat,max}=\frac{V_{C}^{2}}{4V_{G}R},M\left(t\right)=\frac{V_{C}}{2V_{G}}=K_T
\end{array}
$$

BaRho80 confirmed that the positive $I_{bat,max}$ represents the **magnitude** of the maximum reverse current. Reverse charging still has $I_{bat}<0$. The wiki uses $K_T$ consistently in the expression above. The original slide uses $K$ at that point.

$$
\begin{array}{l}
M_{T}\left(t\right)=\left(M\left(t\right)-K_{T}\right)^{2}-K_{T}^{2} \\
\therefore M_{T}\left(t\right)=-K_{T}^{2}
\end{array}
$$

Clamp the command so that $M_T(t)$ stays at or above $-K_T^2$. The model predicts that the same control scheme should work in both directions. The next test leaves the setup alone and sets a negative current reference.

[View slide 21](./assets/power-stage-modeling/slide-21.png)

<a name="slide-22"></a>

## First time-domain test

The simulation was nominally intended to run for 100 seconds, but it blows up and ends prematurely, as BaRho80 confirmed. The figure shows the full trace and a zoom into the transition. The original slide leaves the end time as “????”.

[![First reverse-charging run with a red arrow indicating the zoomed transition](./assets/power-stage-modeling/slide-22.png)](./assets/power-stage-modeling/slide-22.png)

[Original full plot](./assets/power-stage-modeling/reverse-first-run.png) · [Original zoom](./assets/power-stage-modeling/reverse-first-run-zoom.png)

[View slide 22](./assets/power-stage-modeling/slide-22.png)

<a name="slide-23"></a>

## State-space model

Start from the KVL and KCL equations for the RLC branch. Rearrange them to get the derivatives of $i(t)$ and $v_c(t)$ and the output $i_{bat}$. Combine the two states in one vector and integrate the state derivatives to implement the model in PLECS.

The loop equation accounts for the applied voltage, resistive drop, capacitor voltage, and inductor voltage.

$$
M\left(t\right)\cdot V_{g}\left(t\right)-R\cdot i\left(t\right)-v_{c}\left(t\right)-L\cdot \frac{di(t)}{dt}=0
$$

The capacitor equation relates branch current to the rate of change of capacitor voltage.

$$
i\left(t\right)=C\cdot \frac{dv_{c}(t)}{dt}
$$

The two rows give the rates of change of the state variables. The PLECS model integrates these to get current and voltage.

$$
\frac{d}{dt}\left[\begin{matrix}i(t) \\ v_{c}(t)\end{matrix}\right]=\left[\begin{matrix}\frac{1}{L}\cdot \left(M\left(t\right)\cdot V_{g}\left(t\right)-R\cdot i\left(t\right)-v_{c}(t)\right) \\ \frac{1}{C}\cdot i\left(t\right)\end{matrix}\right]
$$

The output relation converts branch current back to battery current.

$$
i_{bat}=M\left(t\right)\cdot i\left(t\right)
$$

[![Converter circuit and the PLECS state-space blocks marked KVL and KCL](./assets/power-stage-modeling/slide-23.png)](./assets/power-stage-modeling/slide-23.png)

[View slide 23](./assets/power-stage-modeling/slide-23.png)

<a name="slide-24"></a>

## New time-domain simulation

The deck reports that the new model works over the plotted interval, $0<t<100$. The plots show battery current, inductor current, and capacitor voltage.

[![Original state-space simulation plots for battery current, inductor current, and capacitor voltage](./assets/power-stage-modeling/state-space-run.png)](./assets/power-stage-modeling/state-space-run.png)

[View slide 24](./assets/power-stage-modeling/slide-24.png)

<a name="slide-25"></a>

## Resistance and inductor notes

### 3/28/2026

The first-order estimate used 83 mΩ for $R$, which gave roughly 1.2 A maximum reverse current at full capacitor charge. The capacitor is not expected to be fully charged in operation, so the expected limit was lower. The proposed fix was to reduce the RL branch resistance, most of which came from the inductor. At the time, the slide called for more copper area and less skin effect.

### 4/1/2026

The switch-cycle average model uses average voltages and currents. It leaves out effects at the 120 kHz switching frequency. The update treats the average signals as low-frequency for this calculation and drops skin effects. The inductor was then rewound to improve DC resistance instead of AC resistance. The new measured resistance was 4 mΩ.

[View slide 25](./assets/power-stage-modeling/slide-25.png)
