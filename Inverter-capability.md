[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Equipment and networks / 07

An inverter can exchange active and reactive power at the same time. Active power transfers energy into or out of storage. Reactive power affects current and the feeder voltage solution. Both occupy the converter's apparent-power capacity.

## Operating region

In the simulator, a rating of $`S`$ kVA bounds the active power $`P`$ in kW and reactive power $`Q`$ in kvar. For a fixed active power, the remaining reactive magnitude follows from the circle

```math
P^2+Q^2\leq S^2
```

A request for 4 kW and 4 kvar requires about 5.657 kVA. A 5 kVA inverter must reduce at least one component. The priority setting selects a point on the circumference, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 490px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/capability.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/capability-wide.svg" width="100%" alt="A 4 kW, 4 kvar request lies outside a 5 kVA circle. Active priority gives 4 kW and 3 kvar. Reactive priority gives 3 kW and 4 kvar.">
</picture>

**Figure 1.** Converter operating region. The red point denotes the request. The square preserves active power and the blue circle preserves reactive power.

With active priority the standalone converter retains 4 kW and has 3 kvar of headroom. With reactive priority it reserves 4 kvar and can supply 3 kW. Both solutions reach the same apparent power. They cause different changes in stored energy when the converter belongs to a battery.

The battery inverter applies the energy and directional limits within the available active-power range. The final reactive ceiling uses actual active power. For example, an energy limit of 2 kW leaves about 4.58 kvar of headroom on a 5 kVA converter. A 4 kvar target then fits even under active priority.

The circular characteristic represents a configured apparent-power limit. A real converter may have a voltage-dependent current limit or a restricted range of power factors. A study that depends on those boundaries needs data for the relevant operating conditions.

## Voltage response

The inverter measures deviation from 1 per unit. The configured deadband is the full width. With a width of 0.02 pu the response is flat from 0.99 through 1.01 pu. Outside that band, the gain multiplies only the part of the deviation beyond the nearest edge.

At 0.97 pu the effective deviation is −0.02 pu. A gain of 10 kvar per unit adds −0.2 kvar to the reactive request. At 1.03 pu it adds +0.2 kvar. The active and reactive priority logic then limits the combination. The sign of the voltage change in the solved installation depends on its impedances and the other connected devices.

A voltage signal bound to the current feeder solution creates a coupled operating point. Each trial voltage changes the reactive target, which changes the feeder solution. The [network calculation](https://github.com/messlem99/communitysim/wiki/Distribution-networks) resolves that dependency inside an interval.

## Sampled protection

The protected battery has a separate voltage input for protection. It retains the completed sample for the next step. The initial retained voltage is 1 pu. The first low sample can therefore coexist with normal output during the interval that produced it.

Consider a 30-second step, a voltage of 0.85 pu during the second interval and 1 pu at every other step. Keep the interlock closed and temperature at 25 °C. With default thresholds and a continuous discharge request, the trip begins at 60 seconds, as Figure 2 illustrates.

<picture>
  <source media="(max-width: 490px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/trip.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/trip-wide.svg" width="100%" alt="Low voltage occurs from 30 to 60 seconds. The trip output stays high from 60 to 150 seconds. Power resumes at 150 seconds.">
</picture>

**Figure 2.** Sampled protection with 30-second intervals and a 60-second reconnection requirement. High levels denote true conditions.

At 60 seconds the retained sample lies below 0.88 pu. The trip suppresses output during the interval starting at that instant. At 90 seconds the retained voltage is healthy again. Two complete healthy intervals accumulate the required 60 seconds. The second of these intervals still reports the trip. The next interval, starting at 150 seconds, can carry power.

The default reset margin of 0.02 pu narrows the permitted reset band to 0.90 through 1.08 pu. A recovered value of 0.89 pu lies inside the ordinary operating range but cannot clear an existing trip. A failed reset condition clears the accumulated healthy time.

## Interpreting a trace

Inspect the target, actual power and trip indicator together. The protected model records the target before ramp limiting. Its next ramp calculation starts at the preceding applied power. A reconnection after several zero-output rows can therefore produce a gradual return to the requested power.

The sampled logic resolves conditions at interval boundaries. An event that begins and clears within a single step can escape the sampled signal entirely. Relay coordination, switching transients and fault current calculations require other physical models and time scales.

---

← [Battery operation](https://github.com/messlem99/communitysim/wiki/Battery-operation)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Distribution networks](https://github.com/messlem99/communitysim/wiki/Distribution-networks) →
