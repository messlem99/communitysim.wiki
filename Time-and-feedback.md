[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Foundations / 04

A meter reports the average power over a completed interval. A battery reports a state at the closing instant. The two records can arrive together even though they describe different portions of the trajectory.

## The first decision

At the opening of [the site run](https://github.com/messlem99/communitysim/wiki/First-simulation), no interval has finished. The grid reading carries an unavailable quality and an empty value. A schedule can issue a command immediately. A controller that requires fresh grid power must apply its missing-data policy.

With zero telemetry delay the next observation contains the 1 kW average for 09:00–09:15 UTC. Both the measurement time and availability time are 09:15. Additional transport delay could move availability later while preserving the original sample time.

## Communication recovery

At 09:30 the site loses gateway access. The battery supplies no power during that interval. Its stored energy remains constant, as Figure 1 shows. Treating a repeated state value as proof of stale telemetry would miss the valid physical explanation.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/energy.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/energy-wide.svg" width="100%" alt="Energy declines until minute 30, remains constant until minute 45 and falls again by minute 60.">
</picture>

**Figure 1.** Stored energy at interval boundaries. Initial energy 4 kWh, discharge efficiency 90%.

At 09:45 the controller receives the 3 kW reading for the outage interval. The default delivery policy allows this observation. With acquisition and delivery checks enabled, a sample acquired offline would leave a gap. The site test measures the time between recovery and usable telemetry. A result of zero intervals means the response occurred at the recovery decision itself.

## Feedback through a delay

Run `energy-workspace run examples/feedback.json > out/feedback.json`. The [feedback circuit](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/feedback.json) uses a delay initialized to zero. A gain of −0.5 converts its output to battery power. With 3 kW of demand and inactive limits, the current import equals 3 kW minus half the preceding import.

The first import is 3 kW. Half of that reading supplies the next discharge request, so import drops to 1.5 kW. A smaller request follows. Each deviation changes sign and halves in magnitude, as Figure 2 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/feedback.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/feedback-wide.svg" width="100%" alt="Grid import alternates around 2 kW with successive deviations of +1, −0.5, +0.25 and −0.125 kW.">
</picture>

**Figure 2.** Meter response to a one-step delay. Dashed line at the 2 kW fixed point.

At equilibrium a constant import plus half that import must equal the 3 kW load. This gives the 2 kW fixed point. The calculation assumes the battery can continue supplying 1 kW. Finite stored energy limits the duration of that operating condition. A longer experiment can encounter an energy bound even when every short-run sample agrees with the recurrence.

## Forecast revisions

The [heating experiment](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/heating.json) contains two predictions for 09:30 UTC. At 09:00 the controller can use the 10 °C prediction issued at 08:30. At 09:15 it can use the revision to 8 °C. Both forecasts concern the same target. Replacing the first with the latest revision before the run would give the earlier decision information from the future.

The actual outdoor input remains 8 °C. The permit schedule is fixed, so this experiment checks the timing of the information made available. A study of forecast value requires a controller whose decisions depend on the forecast.

---

← [Simulation engine](https://github.com/messlem99/communitysim/wiki/Simulation-engine)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Communication timing](https://github.com/messlem99/communitysim/wiki/Communication-timing) →
