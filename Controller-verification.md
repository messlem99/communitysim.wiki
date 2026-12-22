[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Verification and validation / 30

The comparison exercises three radial layouts across three operating points. For each of the nine configurations, the runner executes five permitted controller schedules and seventeen single-defect schedules. Both assessment methods read the same simulation result. They share the feeder, equipment, exogenous inputs, tariff, gateway timing, and initial conditions.

Each trial fixes a feeder and operating point before varying the schedule, as Table 1 outlines.

**Table 1.** Supervisory verification matrix.

| Factor | Values |
| --- | --- |
| Feeder layout | Radial star, shared trunk, split laterals |
| Operating point | Shoulder demand, winter demand, higher PV production |
| Equipment and boundaries | Two participant meters, protected battery inverters, flexible EV load, PV producer, independent communication routes |
| Trace | Twelve 15-minute intervals per run, including recovery |
| Controller variants | One reference, four permitted alternatives, sixteen exercised fault types, one superseded-command fault type |

The source specifies each fault as a single change to the command schedule. An independent check of the raw request, dispatch, or equipment result confirms that the intended fault took effect. For example, swapped reactive support violates the service commitment if the east inverter fails to deliver its required compensation at interval 7. The detailed assessment's original branch-current rule can pass in that same interval if loading stays below 0.46 pu. These are distinct observations. The superseded-command variant changes the sign of a delayed write. A subsequent valid write invalidates it before application, so those nine runs are reported as masked. [Experiment definitions](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/field/supervisory_fixture.py) / [Per-run results](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/field/controller-runs.csv)

## Detection and false positives

The aggregate method flags any change beyond 2% in net grid energy, peak grid power, or cash-flow cost over the complete run, including recovery and the flexibility payment or penalty. Energy and peak power use the feeder slack meter and therefore include feeder losses. Small reference values use fixed floors of 1 kWh, 1 kW, and 0.10 currency units. The detailed method checks the west voltage and import at dispatch, east branch current during reactive support, command timing and permissions, delivered flexibility, EV departure energy, and final battery reserve.

Detection counts depend on the acceptance threshold, as Table 2 shows.

**Table 2.** 144 exercised faults and 45 permitted schedules.

| Method | Details |
| --- | --- |
| Aggregate, 1% deviation | **Detected**: 81<br>**Missed**: 63<br>**False positives**: 27<br>**True negatives**: 18 |
| Aggregate, 2% deviation | **Detected**: 69<br>**Missed**: 75<br>**False positives**: 27<br>**True negatives**: 18 |
| Aggregate, 5% deviation | **Detected**: 27<br>**Missed**: 117<br>**False positives**: 18<br>**True negatives**: 27 |
| Aggregate, 2% adverse changes only | **Detected**: 45<br>**Missed**: 99<br>**False positives**: 27<br>**True negatives**: 18 |
| Detailed | **Detected**: 132<br>**Missed**: 12<br>**False positives**: 0<br>**True negatives**: 45 |

At 2%, both methods detected 69 faults, the detailed method alone detected 63, and both missed 12. The 60% aggregate false-positive rate is relative to the operating requirements for these 45 permitted schedules. For example, shifting recovery to a different tariff can change cost while satisfying the reserve, service, and electrical requirements. The observed rates describe this matrix of repeated fault types and operating points. The matrix gives each topology and operating point equal weight.

The 12 detailed misses were wrong-route or late reactive dispatches in the lower-loading configurations. The declared delivery requirement failed, while branch current stayed within its limit. A second replay added a direct test of the inverter's reactive delivery at the specified interval. It detected 144 of 144 exercised faults with no false positives in the same 45 valid runs. That additional rule was evaluated on this matrix after inspecting the misses.

## Feeder and communication behavior

The shared-trunk winter run illustrates the effect of local dispatch. Moving the battery discharge to the east participant lowers the west bus from **0.9675 to 0.9456 pu** and leaves operating cost unchanged. Reversing the reactive command raises east branch current from **0.4290 to 0.5211 pu** against a **0.46 pu** limit. Its added losses increase net energy by less than 0.01 kWh. In nine radial-star operating comparisons, closed-form voltage and current calculations agree with the feeder solution to within **1.3 × 10⁻¹⁰ pu**. [Feeder equations](https://github.com/messlem99/communitysim/wiki/Feeder-verification)

In the same winter configuration, the closed east path rejects a command issued during its outage. When the path returns, failing to resume dispatch reduces delivered flexibility from **0.625 to 0 kWh**. At the west participant, using a measurement that is 30 minutes old increases the peak from **11.46 to 12.89 kW**. The delayed-write experiment shows a different failure. Omitting the newer zero command allows the queued request to arrive two intervals after issue and apply **−1.25 kW** in interval 10. The reference rejects that queued request as superseded.

## Controller trajectories

Rules, battery MPC, a tabular Q-learning policy, and EMHASS 0.20.0 use the same nine resolved installations and issued forecasts in a second experiment. Each controls west battery active power and starts with stored-energy telemetry unavailable until the first interval completes. EV charging, east-side dispatch, and participant inputs are common. The Q-learning policy trains for 360 episodes per seed on separately generated demand and tariff profiles. Three fixed seeds are evaluated without updating the policy. EMHASS executes its optimizer through the documented HTTP controller lifecycle.

Cost and terminal reserve vary across controller choices, as Table 3 shows.

**Table 3.** Controller outcomes across the study configurations.

| Controller | Details |
| --- | --- |
| Rules | **Mean cash-flow cost**: 5.791<br>**Mean peak (kW)**: 7.644<br>**West intervals below 0.95 pu**: 27<br>**Mean terminal energy (kWh)**: 5.083 |
| Battery MPC | **Mean cash-flow cost**: 5.334<br>**Mean peak (kW)**: 9.678<br>**West intervals below 0.95 pu**: 36<br>**Mean terminal energy (kWh)**: 5.083 |
| Q-learning, seed 11 | **Mean cash-flow cost**: 5.227<br>**Mean peak (kW)**: 7.584<br>**West intervals below 0.95 pu**: 9<br>**Mean terminal energy (kWh)**: 3.050 |
| Q-learning, seed 31 | **Mean cash-flow cost**: 5.106<br>**Mean peak (kW)**: 7.447<br>**West intervals below 0.95 pu**: 0<br>**Mean terminal energy (kWh)**: 3.050 |
| Q-learning, seed 53 | **Mean cash-flow cost**: 6.320<br>**Mean peak (kW)**: 7.886<br>**West intervals below 0.95 pu**: 45<br>**Mean terminal energy (kWh)**: 6.742 |
| EMHASS | **Mean cash-flow cost**: 5.334<br>**Mean peak (kW)**: 9.678<br>**West intervals below 0.95 pu**: 36<br>**Mean terminal energy (kWh)**: 5.083 |

The two lower-cost learned policies finish at the minimum stored energy in these scenarios. MPC and EMHASS give the same displayed totals on the matched cases. EMHASS solves 99 dispatch decisions across the nine runs.

## Measured behavior

Separate measurement studies exercise the equipment models. The EPFL battery reconstruction uses published commands and measured AC waveforms at the transformer branch. Ten of twelve snapshots lie within 25 kW. The maximum error is 47.12 kW in the 500 kW charging capture. At the EPFL two-plug site, the calendar-month station RMSE is 6.76 kW and the connected-period RMSE is 21.39 kW. The hydronic heating replay achieves 0.557 °C held-out room-temperature RMSE under measured thermal forcing. These comparisons establish accuracy at their respective measurement boundaries. [Battery installation](https://github.com/messlem99/communitysim/wiki/Campus-battery) / [Charging station](https://github.com/messlem99/communitysim/wiki/Charging-station) / [Hydronic heating](https://github.com/messlem99/communitysim/wiki/Closed-loop-studies#hydronic-heating-and-room-response)

## Full-system execution

The workload includes scheduled EMS dispatch, six independent battery gateways, measured outputs from the feeder solver, participant settlement, assessment, and full persistent traces. The mixed equipment includes EV arrivals, thermal loads, and PV schedules in addition to the batteries and heterogeneous demand. Each row is a separate process measurement.

Archive storage depends on the interval count as well as network size, as Table 4 records.

**Table 4.** Full-system execution workloads.

| Buses | Details |
| --- | --- |
| 250 | **Components**: 307<br>**Intervals**: 35,040<br>**Elapsed**: 217.90 s<br>**Peak resident memory**: 106.09 MiB<br>**Archive**: 2.36 GB |
| 1,000 | **Components**: 1,057<br>**Intervals**: 672<br>**Elapsed**: 16.59 s<br>**Peak resident memory**: 32.75 MiB<br>**Archive**: 170.20 MB |

All five workload assessments passed in both runs. Wall time includes archive creation. The runs used Python 3.12.14 on an AMD EPYC 9V74 host with a four-CPU execution quota. Reported speed and resident memory depend on the machine, storage, and run length. [Workload definition](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/field/workflow_benchmark.py)

## Reproduction

```sh
python -m pip install . emhass==0.20.0
energy-workspace controller-study --traces \
  --output out/verification > \
  verification.json
python -m field.controller_methods --output \
  out/methods > methods.json
python -m field.controller_figures \
  out/verification/campaign.json methods.json \
  --output out/figures
python -m field.workflow_benchmark --mixed \
  --buses 250 --intervals 35040
python -m field.workflow_benchmark --mixed \
  --buses 1000 --intervals 672
```

The verification output includes the experiment hashes, fault definitions, raw operational witnesses, method verdicts, and optional full interval records. The controller-method output includes the learned tables and the matched power, voltage, and current trajectories.

---

← [Evidence qualification](https://github.com/messlem99/communitysim/wiki/Evidence-qualification)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Feeder verification](https://github.com/messlem99/communitysim/wiki/Feeder-verification) →
