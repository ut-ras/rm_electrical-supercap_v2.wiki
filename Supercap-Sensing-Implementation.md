# Sensing implementation

[Back to the power-stage notes](Supercap-Power-Stage-Modeling) · [Previous section](Supercap-Disturbance-Rejection-and-Robustness) · [Next section](Supercap-Kalman-Filtering)

<a name="slide-33"></a>

## Section 4

The controller needs readings that represent the current and voltage used in the model. The previous section showed why a sample near a switch transition can be misleading. Here we use the PWM timer events to choose sample points, then check how long it takes for a new measurement to affect the duty command.

Read the timing diagrams in order. The first sampling choice changes as we consider low conversion ratios, switching noise, and the shadow-register update. The MSPM0 section returns to this timing when it lays out the work for each cycle.

[View slide 33](./assets/power-stage-modeling/slide-33.png)

<a name="slide-34"></a>

## ADC and PWM timer events

The internal counter follows the carrier (yellow). An output can change when the counter crosses the compare value (orange) going up, crosses it going down, reaches the maximum, or reaches zero. The timer can count up, down, or up and down. The diagram shows up-down count.

[![Carrier, compare value, and configurable events at both compare crossings, maximum, and zero](./assets/power-stage-modeling/slide-34.png)](./assets/power-stage-modeling/slide-34.png)

[View slide 34](./assets/power-stage-modeling/slide-34.png)

<a name="slide-35"></a>

## Timing the two half-bridges

With an up-down counter, both bridges go high at zero. One goes low at the compare crossing on the way up and the other goes low at the compare crossing on the way down. The diagram relates those events to the scope traces and marks the intervals where both bridges are high, HB1 is high while HB2 is low, and both are low.

[![Original scope trace and corresponding up-down timer diagram for H-bridge switching](./assets/power-stage-modeling/slide-35.png)](./assets/power-stage-modeling/slide-35.png)

[View slide 35](./assets/power-stage-modeling/slide-35.png)

<a name="slide-36"></a>

## First idea for sampling current

We care about the switch-cycle average inductor current (green). In the sketch the instantaneous current (cyan) crosses that average twice per cycle, at the timer minimum and maximum. At the falling crossing (grey), both half-bridges go high and introduce common-mode noise. At this point in the design, the rising crossing (white) looks better for sampling.

[![Current ripple and average-current crossings relative to the two half-bridge states and timer](./assets/power-stage-modeling/slide-36.png)](./assets/power-stage-modeling/slide-36.png)

[View slide 36](./assets/power-stage-modeling/slide-36.png)

<a name="slide-37"></a>

## What changes at low conversion ratio

As $M$ approaches zero, measuring at the maximum count can coincide with a large spike. The converter tries to do the cycle's inductor charging in a very short interval, as short as 12.5 ns in the discussion. The common-mode noise from both bridges going high at zero is more manageable for current sampling. That changes the choice from the previous slide.

[![Low-conversion-ratio timing showing the compare crossings bunching near the timer maximum](./assets/power-stage-modeling/slide-37.png)](./assets/power-stage-modeling/slide-37.png)

[View slide 37](./assets/power-stage-modeling/slide-37.png)

<a name="slide-38"></a>

## Update delay with sampling at zero

The PWM compare-value update is shown at zero through the shadow load register, labelled `TIMx.LOAD` for the MSPM0. When you sample at the start of the cycle, the new duty value takes effect at the next zero. If measurement and computation are quick, that leaves a wait before the new value takes effect. The slide calls out the effect of that delay on stability.

[![Zero-count measurement, computation interval, and one-cycle wait before the new PWM takes effect](./assets/power-stage-modeling/slide-38.png)](./assets/power-stage-modeling/slide-38.png)

[View slide 38](./assets/power-stage-modeling/slide-38.png)

<a name="slide-39"></a>

## Invert the timer

Invert the timer so that the chosen measurement point lands at the maximum count. The duty update still happens at zero, half a switching period earlier than in the previous arrangement. The improvement is small. If measurement plus computation takes longer than a half cycle, the change can backfire.

[![Inverted carrier with sample marks at maximum count and an update at the intervening zero](./assets/power-stage-modeling/slide-39.png)](./assets/power-stage-modeling/slide-39.png)

[View slide 39](./assets/power-stage-modeling/slide-39.png)
