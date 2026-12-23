# Kalman filtering

[Back to the power-stage notes](Supercap-Power-Stage-Modeling) · [Previous section](Supercap-Sensing-Implementation) · [Next section](Supercap-MSPM0-Implementation)

<a name="slide-40"></a>

## Section 5

Even with a sample time chosen, the readings have uncertainty. We can also predict inductor current and capacitor voltage from the state-space model, but that prediction has its own errors. This section puts the two estimates side by side and starts a discrete-time model for combining them.

The slides stop at that setup. The MSPM0 section uses Kalman-filter blocks in its data flow and budgets time for them. The update below uses the indexing BaRho80 confirmed for this model.

[View slide 40](./assets/power-stage-modeling/slide-40.png)

<a name="slide-41"></a>

## Sensing versus dead reckoning

Start with the current and capacitor-voltage model from the reverse-charging section.

$$
\frac{d}{dt}\left[\begin{matrix}i(t) \\ v_{c}(t)\end{matrix}\right]=\left[\begin{matrix}\frac{1}{L}\cdot \left(M\left(t\right)\cdot V_{g}\left(t\right)-R\cdot i\left(t\right)-v_{c}(t)\right) \\ \frac{1}{C}\cdot i\left(t\right)\end{matrix}\right]
$$

- **Dead reckoning.** Given starting values of $i(t)$ and $v_c(t)$ and the command $M(t)$ over time, the model predicts the state. The slide describes the estimate as immune to process noise and notes that error accumulates. Unmodeled behavior and inaccurate starting values can both cause error.
- **Sensing.** Measure the two state variables directly and apply gains $H_i$ and $H_v$. The sensor readings are noisy, and the slide describes their error as bounded.

The deck shows an Euler step for the model and the sensor estimates at samples $n$ and $n+1$.

The Euler step predicts the next state using the current state and its rate of change. Here $T_s$ is the sample interval.

$$
\left[\begin{matrix}i[n] \\ v_{c}[n]\end{matrix}\right]\to \left[\begin{matrix}i[n+1] \\ v_{c}[n+1]\end{matrix}\right]\approx \left[\begin{matrix}i\left[n\right] \\ v_{c}\left[n\right]\end{matrix}\right]+T_{s}\cdot \frac{d}{dt}\left[\begin{matrix}i(t) \\ v_{c}(t)\end{matrix}\right]
$$

The measured estimate uses sensor gains to convert the readings at sample $n$.

$$
\left[\begin{matrix}i[n] \\ v_{c}[n]\end{matrix}\right]=\left[\begin{matrix}H_{i}\cdot i_{sens}[n] \\ H_{v}\cdot v_{c,sens}[n]\end{matrix}\right],
$$

The same conversion applies to the next set of readings.

$$
\left[\begin{matrix}i[n+1] \\ v_{c}[n+1]\end{matrix}\right]=\left[\begin{matrix}H_{i}\cdot i_{sens}[n+1] \\ H_{v}\cdot v_{c,sens}[n+1]\end{matrix}\right]
$$

These estimates have different uncertainties. The question for this section is whether combining them gives a better estimate.

[View slide 41](./assets/power-stage-modeling/slide-41.png)

<a name="slide-42"></a>

## Discrete-time state-space equation

The slide uses an Euler approximation with sample interval $T_s$. The continuous-time equation is the same as above. The discrete-time step below includes BaRho80’s correction to the current index.

$$
\left[\begin{matrix}i[n] \\ v_{c}[n]\end{matrix}\right]=\left[\begin{matrix}i[n-1] \\ v_{c}[n-1]\end{matrix}\right]+T_{s}\left[\begin{matrix}\frac{1}{L}\cdot \left(M[n]\cdot V_{g}[n]-R\cdot i[n]-v_{c}[n]\right) \\ \frac{1}{C}\cdot i[n]\end{matrix}\right]
$$

BaRho80 confirmed that every term inside the part multiplied by $T_s$ uses sample $[n]$, including $i[n]$ in the second row. The preceding state stays at $[n-1]$. The original image below still shows $i(t)$ in that second row.

[![Source continuous- and discrete-time state-space equations with the mixed indices visible](./assets/power-stage-modeling/slide-42.png)](./assets/power-stage-modeling/slide-42.png)

[View slide 42](./assets/power-stage-modeling/slide-42.png)
