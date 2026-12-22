[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Equipment and networks / 08

A meter gives the exchange at its own connection. A network model determines how the location of that exchange affects voltage and upstream power. Two installations with the same total demand can have very different voltage margins if their demand lies at different distances from the supply.

## Radial branch model

The feeder has a slack bus with fixed voltage and one path from that bus to each downstream bus. Each branch has a series resistance and reactance. The current supplying a downstream load passes through both, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/series.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/series-wide.svg" width="100%" alt="A source feeds a receiving bus through a series resistance and inductive reactance. The current reference points toward the load.">
</picture>

**Figure 1.** Balanced per-phase equivalent. Sending voltage Vₛ, receiving voltage Vᵣ and current I. The load absorbs active power P and reactive power Q.

The voltage difference is the complex product of current and impedance. With $`j`$ denoting the imaginary unit, the branch relation is

```math
V_s-V_r=(R+jX)I
```

For a single receiving load with complex power $`P+jQ`$, the current equals the complex conjugate of power divided by voltage, with the conjugation applied to the entire quotient. A lower receiving voltage increases the current needed to sustain constant power. That increased current can produce a further voltage drop.

## Base quantities

The per-unit system expresses each quantity as a ratio to its base. Use the same three-phase apparent-power base throughout the feeder. For a line-to-line voltage base in kV and an apparent-power base in MVA, the impedance base in ohms is the squared voltage base divided by the power base.

A 400 V feeder on a 100 kVA base has a base impedance of 1.6 Ω. A series resistance of 0.032 Ω becomes 0.02 pu. Expressing the base as 100 MVA by mistake would multiply the per-unit resistance by one thousand. An implausibly low voltage or a failed solve can originate in this conversion.

A per-unit current also requires its base before comparison with a cable rating. The three-phase current base for the same example is 100,000 divided by the product of 400 and the square root of three, or about 144.34 A. A branch current of 0.5 pu then represents about 72.17 A.

## A two-bus calculation

Let the slack voltage be 1 pu, the branch resistance 0.1 pu and the reactance zero. A 3 kW load on a 10 kVA base consumes 0.3 pu at unity power factor. Denote the positive real receiving voltage by $`V`$. Substitution of the receiving current into the branch relation gives

```math
V^2-V+0.03=0
```

The high-voltage root is approximately 0.9690416 pu. The receiving current is about 0.309584 pu. Multiplying its square by 0.1 and then by 10 kVA yields about 0.09584 kW of real loss. The source must supply about 3.09584 kW.

The [community example](https://github.com/messlem99/communitysim/wiki/Feeder-walkthrough) includes reactive exchange at the west inverter. That extra current explains why the analytical unity-power-factor result differs slightly from the full solution. Agreement to four voltage decimals can hide the effect in the loss calculation.

## Voltage-dependent loads

The ZIP model represents fractions of nominal demand with constant impedance, constant current and constant power behavior. Let $`z`$ and $`i`$ denote the impedance and current fractions. Their sum cannot exceed one. At voltage magnitude $`v`$ in per unit the model multiplies both nominal active and reactive demand by

```math
m(v)=(1-i-z)+iv+zv^2
```

At nominal voltage all three terms have the same normalized response. Away from nominal voltage their slopes differ, as Figure 2 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/zip.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/zip-wide.svg" width="100%" alt="Constant power stays flat, constant current follows voltage and constant impedance follows the square of voltage.">
</picture>

**Figure 2.** Normalized electrical demand. Dashed black denotes constant power, dotted blue constant current and solid green constant impedance.

A 10 kW nominal load with 40% impedance, 30% current and 30% power draws 8.84 kW at 0.9 pu. Its multiplier is 0.30 + 0.27 + 0.324. A constant-power model would retain the full 10 kW and draw more current at that voltage. Choosing the fractions changes both the estimated demand and the voltage that the solver must find.

## Numerical solution

For fixed bus powers the backward sweep sums load currents and downstream branch currents toward the slack. The forward sweep starts at the slack and subtracts each complex branch drop. Repeating the sweeps updates the voltages used in the next current calculation.

When a device responds to the bus voltage, an outer iteration also updates the equipment inputs. It starts with the slack magnitude for each coupled input. Each trial evaluates equipment from the same interval-start state, solves the feeder and compares the resulting bus magnitudes with the trial inputs.

The relaxation factor determines how much of the difference enters the next trial. A smaller factor can reduce oscillation between competing responses. It can also increase the required iteration count. The convergence check uses the difference between solved and trial values before relaxation. A small update caused only by a small relaxation factor cannot pass that check by itself.

The runtime commits the equipment state once after convergence. On a failure, retain the interval time and inspect the base quantities, the branch impedances, the load level and the local voltage response. A converged power flow can still violate a voltage limit. The numerical tolerance and the operating threshold answer separate questions.

## Reactive power at a meter

For equipment that publishes reactive power, the engine uses that output directly. For other attached equipment the feeder can supply a ratio of reactive to active power. The ratio applies to the signed sum of those remaining contributions. Applying the ratio a second time to an inverter with an explicit reactive output would double-count part of the demand.

The [independent solver comparison](https://github.com/messlem99/communitysim/wiki/Feeder-verification) provides a useful check of a new network conversion. Match the slack voltage, power base, line data and sign conventions before attributing a residual to the numerical method.

---

← [Inverter capability](https://github.com/messlem99/communitysim/wiki/Inverter-capability)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Flexible demand](https://github.com/messlem99/communitysim/wiki/Flexible-demand) →
