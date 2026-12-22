[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Equipment and networks / 06

A storage system shifts energy between intervals. Its power rating describes how quickly it can exchange energy. The energy already in the battery and the room left for charging determine how long that exchange can continue. A dispatch study needs both limits at the start of every interval.

## AC power and stored energy

Consider the [site battery](https://github.com/messlem99/communitysim/wiki/First-simulation) with 10 kWh capacity, 4 kW ratings in both directions and 90% efficiency in each direction. Charging at 4 kW for 15 minutes consumes 1 kWh at the AC terminals and adds 0.9 kWh internally. Discharging at 4 kW for the same duration supplies 1 kWh to the AC bus and removes about 1.111 kWh internally.

The different arithmetic follows from where the power is measured. During charge, the loss lies between AC input and stored energy. During discharge, the battery must supply the useful AC output and the loss. Returning the 0.9 kWh stored in the first step yields 0.81 kWh at the bus. The implied round-trip efficiency is 81% under these assumptions.

A unit efficiency setting removes this conversion loss from the energy balance. It can be useful for isolating the influence of a tariff, but the result then excludes a physical cost of cycling.

## Limits imposed by the next interval

For a fixed step length, the energy constraints become power bounds. The state near empty limits discharge. The state near full limits charging. Between them both directions can reach the nameplate rating, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/reserve.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/reserve-wide.svg" width="100%" alt="The discharge ceiling rises from zero to 4 kW at 1.111 kWh. The charging ceiling drops from 4 kW above 9.1 kWh to zero at full charge.">
</picture>

**Figure 1.** Available AC power magnitudes for a 10 kWh battery. Solid blue denotes discharge and dashed green denotes charge. Both efficiencies are 0.9.

At 0.5 kWh the battery has 0.45 kWh available for AC discharge. Distributed over 0.25 h this gives 1.8 kW. A constant request of −4 kW therefore produces −1.8 kW over the interval. The corresponding closing energy is zero. At a five-minute resolution the same initial energy can sustain the full request during the first step. It cannot sustain that output for three consecutive steps.

For a starting energy of 9.8 kWh the remaining internal capacity is 0.2 kWh. The AC energy needed to fill it is 0.2 divided by 0.9, or about 0.222 kWh. A full quarter-hour request is limited to about 0.889 kW. The two calculations use the same efficiency value on opposite sides of the conversion.

## Reserve and override

A reserve in a controller is a decision criterion. A minimum energy in the protected battery is a local operating constraint. The distinction matters when a controller reads an old state or when its command persists for several steps.

Take a 2 kWh floor and an initial 2.1 kWh. A controller that checks only whether energy exceeds 2 kWh can request a large discharge. With 90% discharge efficiency the protected battery can deliver at most 0.09 kWh before reaching the floor. The maximum quarter-hour discharge is 0.36 kW. The same calculation with a zero floor would allow the 4 kW rating.

A participant override takes precedence over the supervisory target when supplied. A zero override is an explicit target. For a protected battery the permitted ramp still acts on the target. An override therefore need not cause an immediate transition to zero applied power. An interlock or trip can suppress power independently of that ramp.

## Temperature and power availability

The protected model accepts temperature as an external input. Its default rating remains available through 40 °C and decreases linearly to zero at 55 °C, as Figure 2 illustrates. The input must come from the scenario or another modeled source. The derating calculation alone cannot predict a cell temperature trajectory.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/derating.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/derating-wide.svg" width="100%" alt="A 4 kW discharge rating remains constant through 40 degrees Celsius and decreases to zero at 55.">
</picture>

**Figure 2.** Thermal ceiling before other limits. Default derating and trip thresholds, 4 kW discharge rating.

At 47.5 °C half of the rating remains. A 4 kW battery then has a 2 kW thermal ceiling. If the energy calculation permits only 0.36 kW, the applied magnitude still cannot exceed 0.36 kW. Multiplying that energy ceiling by the thermal factor a second time would give an incorrect result.

Crossing the trip threshold changes the state of the protection logic. Cooling from 55 °C to 45 °C leaves the unit tripped even though the static characteristic would permit positive power. The default reset temperature is 35 °C. Reconnection also depends on voltage, the interlock and the healthy duration.

## Model selection

A comparison of dispatch strategies should use a model that resolves the mechanism under study, as Table 1 indicates.

**Table 1.** Storage models and the measurements needed to interpret their outputs.

| Model: Interpretation |
| --- |
| `battery`<br>Signed AC exchange and energy balance with directional efficiency, availability and power limits |
| `battery_inverter`<br>Battery dispatch with an apparent-power rating and reactive response |
| `protected_battery`<br>Additional reserve, thermal, ramp, interlock and sampled voltage behavior |
| `cell`<br>Terminal voltage under an imposed current and specified electrical parameters |

The cell circuit in [Equipment models](https://github.com/messlem99/communitysim/wiki/Equipment-models#cell-equivalent-circuit) uses positive current for charging. Its voltage response depends on prior polarization. A successful cell pulse reproduction supplies evidence about that circuit under the tested conditions. Applying it to a complete installation would require a representation of pack configuration, converter control and measurement boundaries.

---

← [Communication timing](https://github.com/messlem99/communitysim/wiki/Communication-timing)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Inverter capability](https://github.com/messlem99/communitysim/wiki/Inverter-capability) →
