[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Equipment and networks / 12

The heating experiment distinguishes permission to heat from thermostat demand. An enabled heat pump can draw zero electrical power while the room remains inside the thermostat deadband.

## Curtailment

Run the command in a shell that allows inspection after a nonzero exit.

```sh
energy-workspace run examples/heating.json > \
  out/heating.json
```

Expect exit status 1. Open `out/heating.json` and inspect `tests.comfort`. The simulation completed all eight intervals. The minimum recorded room temperature was 18.643 °C against a 19 °C lower bound.

The room starts at 20 °C with outdoor air at 8 °C. Conductance of 0.6 kW per degree gives 7.2 kW of initial heat loss. With 5 kWh per degree of thermal capacity, the passive time constant is about 8.33 hours. The first quarter-hour ends at 19.645 °C. The second ends at 19.301 °C.

The controller then blocks heating for two intervals. The temperature drops below the comfort limit before the permission returns, as Figure 1 shows.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/heat.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/heat-wide.svg" width="100%" alt="Room temperature falls below 19 °C at minute 45, reaches 18.643 °C at minute 60 and recovers above 19 °C at minute 105.">
</picture>

**Figure 1.** Room temperature at interval ends and initialization. Dashed line at 19 °C. Heating blocked during minutes 30–60.

## Interpreting the timestamp

The assessment identifies the offending interval by its 09:45 UTC start. The minimum is the temperature at 10:00, the end of that interval. An operator comparing the report with a sensor sampled at 09:45 would otherwise match the error to the wrong measurement.

The heat pump draws 3 kW after permission returns. Its coefficient of performance of 3 gives 9 kW of thermal input. At the minimum temperature, heat loss is about 6.39 kW. Only the difference contributes to reheating. Four enabled intervals consume 3 kWh of electricity and bring the room to 19.136 °C.

## Release criterion

```sh
energy-workspace release examples/release.json --jobs 2 \
  --junit out/release.xml > out/release.json
```

The [release plan](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/release.json) supplies a candidate that permits heating throughout the run. The thermostat still determines when the heat pump draws power. The minimum under that candidate is 19.301 °C. Both the successful release and the unsuccessful curtailment test use the same comfort bound.

A comparison of energy savings needs a common end condition. A controller that leaves the room cooler has deferred part of the heating demand. Extend both runs through recovery and record temperature at the end of that period alongside electricity use.

---

← [Feeder walkthrough](https://github.com/messlem99/communitysim/wiki/Feeder-walkthrough)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Controller design](https://github.com/messlem99/communitysim/wiki/Controller-design) →
