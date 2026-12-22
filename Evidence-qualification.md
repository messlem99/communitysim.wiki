[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Verification and validation / 29

Field qualification runs a configured simulation from initial conditions, schedules, and external inputs. It opens the observed outcomes after execution. Each reference value is compared at the signal's declared observation time. For a state reported at interval end, the outcome time must be the interval end. A missing sample yields an inconclusive verdict. Reference data and experiment files are pinned by SHA-256.

The case name determines the comparisons that must be present, as Table 1 specifies.

**Table 1.** Required evidence by case.

| Case: Details |
| --- |
| **STREAM**<br>**Required evidence**: Battery dispatch schedule, initial energy, duration, operating limits, and independent measured power and stored energy<br>**Comparison keys**: `battery_power`, `stored_energy` |
| **Dingle**<br>**Required evidence**: Meter boundaries, installed equipment and operating inputs, and independently measured meter power<br>**Comparison keys**: `meter_power` |
| **ATE**<br>**Required evidence**: The published tariff, metering and eligibility rules, evaluation window, and a published settlement total<br>**Comparison keys**: `settlement_total` |

These case names select assessment requirements for an evidence manifest.

The model consumes operating inputs while the assessor retains outcomes for comparison, as Figure 1 illustrates. Using measured battery power to force the same power being scored would remove the independent test.

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/evidence-portrait.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/evidence.svg" width="100%" alt="Simulation and reference preparation use separate inputs.">
</picture>

**Figure 1.** Prediction and reference preparation before residual calculation.

## Evidence Manifest

Run `energy-workspace evidence manifest.json` or `python main.py evidence manifest.json`. Supply the following manifest entries.

The manifest distinguishes forcing data from measured outcomes, as Table 2 details.

**Table 2.** Evidence manifest entries.

| Entry: Value |
| --- |
| `case`<br>`stream`, `dingle`, or `ate` |
| `source`, `conditions`<br>Dataset and publication identifier, installation and instrument details, operating conditions, timestamp convention, and basis for the tolerance |
| `experiment`<br>Object with a relative `file` and its hexadecimal `sha256`. The experiment uses a scheduled controller. |
| `observations`<br>For trace comparisons, a separate `file` and `sha256`. This is a CSV with a timezone-aware `time` column and numerical outcome columns in simulator units. |
| `window`<br>Half-open range of interval indexes selected independently of the results |
| `comparisons`<br>Map from comparison name to a confirmed signal path, outcome column, and `max_error`. For economic totals, use `mode: "settlement"` and the independently published `expected` number. |

For Dingle, bind gross demand, device availability, weather and controller inputs as applicable. Keep the meter trace separate. A meter trace that already includes controlled equipment cannot serve as uncontrolled demand alongside a simulation of that same equipment. For battery state expressed as state of charge, convert it using the independently documented energy basis and account for the uncertainty in that conversion.

For ATE, compare the complete settlement period under matching rules and identify the currency, period and cost basis. A published monetary total provides a reference for accounting only under those assumptions. Any fitting or calibration belongs outside the held-out window.

## Controller Defect Campaign

Run `energy-workspace campaign --summary` for the verdicts or omit `--summary` to retain every trace. The campaign builds its configurations in memory and needs no input datasets. It compares a defined reference controller with one seeded defect per case. Each detector checks an independently calculated requirement.

Different defects first appear at different points in the trace, as Table 3 illustrates.

**Table 3.** Seven seeded changes and observed effects.

| Defect / Evidence: Reference to mutated |
| --- |
| **Stale telemetry reused**<br>**Evidence**: Requests issued with a reading outside the permitted age<br>**Reference to mutated**: 0 to 2 |
| **Reversed battery sign**<br>**Evidence**: First interval battery power<br>**Reference to mutated**: −2 to +2 kW |
| **Derating ignored**<br>**Evidence**: Flexibility delivered across 100 sites<br>**Reference to mutated**: 25 to 0 kWh |
| **Dispatch fails after outage**<br>**Evidence**: Battery power on the restored interval<br>**Reference to mutated**: −2 to 0 kW |
| **EV departure ignored**<br>**Evidence**: Energy before disconnection<br>**Reference to mutated**: 3 to 1 kWh |
| **Recovery demand scheduled at the higher tariff**<br>**Evidence**: Cost of restoring 1 kWh<br>**Reference to mutated**: 0.10 to 0.60 currency units |
| **Depletion counted as savings**<br>**Evidence**: Stored energy remaining at the end<br>**Reference to mutated**: 5 to 1 kWh, with an adjusted cost increase of 2 and zero cash-flow change |

The cases measure detection of these seven changes on the specified models. They provide no estimate of the prevalence of defects in other implementations. See the [campaign implementation](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/campaign.py).

## Installation Measurement Packages

Use `case: "installation"` for a configured installation. Include a `meter_power` comparison and add observable equipment and network quantities appropriate to the acceptance scope, such as battery power, stored energy, charger power, room temperature, and bus voltage. Each trace comparison declares its simulator `unit` and threshold `max_error`. Select `statistic: "absolute_max"`, `"rmse"`, or `"absolute_bias"`. The report includes all three quantities, with bias signed as simulated minus observed, and identifies the worst timestamp. An optional comparison `window` selects a half-open interval range within the experiment's held-out window.

For each referenced forcing file, include a `file` and `sha256` object in `forcing`, with paths relative to the manifest. Choose the scoring windows and tolerances before evaluation. Record command timing, initial conditions, operating modes, losses between the modeled and measured boundaries, and instrumentation details in `conditions`. A missing timestamp or an empty observation cell yields an inconclusive trace verdict. The [charging station replay](https://github.com/messlem99/communitysim/wiki/Charging-station) produces a complete package from public measurements.

---

← [Tests](https://github.com/messlem99/communitysim/wiki/Tests)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Controller verification](https://github.com/messlem99/communitysim/wiki/Controller-verification) →
