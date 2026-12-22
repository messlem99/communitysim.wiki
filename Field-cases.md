[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Field studies / 33

The [supervisory controller comparison](https://github.com/messlem99/communitysim/wiki/Controller-verification) reports paired detection and false-positive rates, closed-loop trajectories, and full-system workloads.

The [two-plug charging station replay](https://github.com/messlem99/communitysim/wiki/Charging-station) compares a full month of combined and per-plug AC power under a shared station limit.

The [measured equipment and closed-loop experiments](https://github.com/messlem99/communitysim/wiki/Closed-loop-studies) cover charging station AC power, hydronic heating and room response, EMHASS dispatch and archived time-series execution.

The studies compare published simulation outputs, recorded electrical measurements, and an independent feeder solver. The [examples](https://github.com/messlem99/communitysim/wiki/Examples) provide the deterministic inputs used for software checks.

The independent reference varies with the physical boundary, as Table 1 outlines.

**Table 1.** Source data and assessed quantities.

| Case | Details |
| --- | --- |
| [Isle of Eigg](#isle-of-eigg) | **Source data**: Published electricity demand inputs and modeled hourly energy balance<br>**Compared quantity**: Reconstructed supply and independently rebuilt demand against the published demand output |
| [Daijiapu microgrid](#daijiapu-microgrid) | **Source data**: One-minute EMS feeder power and the authors' moving-average series<br>**Compared quantity**: Reconstructed moving average on a held-out block |
| [Nissan Leaf cell](#nissan-leaf-cell) | **Source data**: Recorded discharge-pulse current and measured cell voltage<br>**Compared quantity**: Voltage from the equivalent circuit against five held-out pulses |
| [EPFL battery installation](https://github.com/messlem99/communitysim/wiki/Campus-battery) | **Source data**: Published setpoints and synchronized three-phase waveforms at a 20 kV connection<br>**Compared quantity**: Measured AC power averaged over fixed before and after windows |
| [Balanced feeder reference](https://github.com/messlem99/communitysim/wiki/Feeder-verification) | **Source data**: 33-, 69-, and 141-bus cases solved with pandapower's Newton–Raphson method<br>**Compared quantity**: Voltage, slack power, branch current, and branch loss agreement over 21 operating points |

## Isle of Eigg

Run `python main.py field eigg`. The command saves an experiment and full evidence report under `out/field`. Exit status 1 records the demand discrepancy. Both assessments are included in the report. With `--rebuild`, the command downloads the pinned source files and rebuilds the experiment from scratch. [Published model and inputs](https://github.com/TahaAhmedSiddiqui/Energy-Modelling---Isle-of-Eigg/tree/86a3469f1191de291043b62e3cb0fee3746cff2d)

The replay sums all electricity balance entries other than the published demand row, including signed storage and curtailment flows. It compares that reconstruction against the demand row for each of the 8,760 hours. A second assessment derives demand separately by multiplying the annual electricity demand input by each published hourly profile fraction. The packaged data preserve both series and the observed discrepancy. The successful balance check establishes internal closure of the published model output. The original island operating measurements and optimization decisions are outside the replay evidence. [Current scenario notebook and results](https://github.com/TahaAhmedSiddiqui/Energy-Modelling---Isle-of-Eigg/tree/86a3469f1191de291043b62e3cb0fee3746cff2d/1.%20Current%20Scenario)

The hourly accounting closes to within $`10^{-6}`$ kW and reconstructed supply totals 334,608.3838 kWh. Demand rebuilt from the stated annual input and profile totals 294,064.0880 kWh. The published output exceeds the rebuilt demand by 40,544.2958 kWh, with the same direction of difference in every month, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/eigg.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/eigg-wide.svg" width="100%" alt="Monthly published consumption exceeds the independent reconstruction throughout the year.">
</picture>

**Figure 1.** Published demand minus profile-derived demand by model month.

## Daijiapu Microgrid

Run `python main.py field qiling`. The generated `out/field/qiling.json` records measured feeder power, the published moving average, and both reconstructed traces. The author workbook is downloaded locally and checked against its pinned SHA-256. The upstream repository declares no license, so the workbook and derived time series are excluded from this repository. Confirm use rights with the publisher for commercial redistribution. [Author workbook and measurement description](https://github.com/tycmj-seu/Measured-power-data-in-Qiling-line/tree/e18bc5d9ae529d209619cc29fa87b77400f35e9b)

The workbook supplies 1,440 one-minute EMS samples and the authors' moving-average output. On elapsed minutes 60–659, the reconstruction selects the odd centered window between 1 and 121 minutes with the lowest squared error, then estimates a constant offset from the same calibration block. It evaluates those fixed parameters on minutes 780–1,379. The method inferred a 61-minute window and an offset of approximately −0.9870 kW. Holdout RMSE is 0.9870 kW before the offset and approximately 0.0000294 kW after applying it. The centered filter uses future samples and is an offline reproduction of the published trace. The case provides no evidence about live EMS control or storage dispatch. [Workbook](https://github.com/tycmj-seu/Measured-power-data-in-Qiling-line/blob/e18bc5d9ae529d209619cc29fa87b77400f35e9b/Original%20Data%20and%20Simulation%20Results.xlsx)

Both sources index their examples by elapsed hour. The displayed calendar dates are plotting anchors. The reports carry upstream URLs and SHA-256 values for the exact source revisions.

## Nissan Leaf Cell

Run `python main.py field leaf`. Add `--rebuild` to recreate the case from the pinned measurement file. The pinned source contains current and terminal-voltage measurements from discharge pulses on a 2013 Nissan Leaf cell maintained at 25 °C ambient temperature. The experiment uses one-second samples from each 30-second discharge pulse. The applied current is the measured pulse input. The final preceding rest voltage initializes each pulse. [Oak Ridge National Laboratory data](https://doi.org/10.5281/zenodo.2580327) / [Pinned measurement files](https://github.com/batterysim/nissan-leaf-data/tree/b2222ed14a678424c1ba4cd07b4adea38b9d08b0)

The first-order circuit is fitted on pulses 1, 3, 5, 7, and 9 and evaluated on the other five. Pooled held-out voltage RMSE is 10.37 mV over 150 samples. Pulse 10 exceeds the 20 mV assessment limit with an RMSE of 20.73 mV. Its residual becomes positive after the first portion of the pulse, as Figure 2 illustrates. The command returns status 1 and preserves the per-pulse and pooled results. [Circuit and equations](https://github.com/messlem99/communitysim/wiki/Equipment-models#cell-equivalent-circuit)

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/pulse.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/pulse-wide.svg" width="100%" alt="Voltage residual changes sign during the pulse and reaches about 37 mV.">
</picture>

**Figure 2.** Cell voltage residual at 25 °C. Simulated minus measured voltage, dashed zero reference.

A pooled error can mask a pulse outside the limit, as Table 2 shows.

**Table 2.** Held-out voltage residuals at 25 °C.

| Held-out pulse | Details |
| --- | --- |
| 2 | **Samples**: 30<br>**Voltage RMSE (mV)**: 2.30<br>**Maximum absolute error (mV)**: 3.67<br>**20 mV RMSE verdict**: Pass |
| 4 | **Samples**: 30<br>**Voltage RMSE (mV)**: 6.50<br>**Maximum absolute error (mV)**: 9.03<br>**20 mV RMSE verdict**: Pass |
| 6 | **Samples**: 30<br>**Voltage RMSE (mV)**: 5.85<br>**Maximum absolute error (mV)**: 7.68<br>**20 mV RMSE verdict**: Pass |
| 8 | **Samples**: 30<br>**Voltage RMSE (mV)**: 5.06<br>**Maximum absolute error (mV)**: 6.44<br>**20 mV RMSE verdict**: Pass |
| 10 | **Samples**: 30<br>**Voltage RMSE (mV)**: 20.73<br>**Maximum absolute error (mV)**: 36.56<br>**20 mV RMSE verdict**: Fail |
| Pooled | **Samples**: 150<br>**Voltage RMSE (mV)**: 10.37<br>**Maximum absolute error (mV)**: 36.56<br>**20 mV RMSE verdict**: Pass |

The fit searches a polarization time constant from 1 to 60 s and solves for ohmic and polarization resistances by least squares. It rejects candidates with a negative resistance. It selects a 25 s time constant, an ohmic resistance of 1.6755 mΩ and a polarization resistance of 1.5347 mΩ. The held-out responses supply current and their own preceding measured rest voltages as boundary and initial conditions. The assessment uses voltage samples 1 through 30 s after each pulse begins. The concatenated simulator timestamps index the selected pulses. The report retains the original pulse start times in seconds. The five measurements represent held-out discharge events from one cell and temperature. They establish the voltage error for this condition without exercising pack control or changes in ambient temperature. [Pulse selection and fitting](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/field/leaf.py)

## EPFL battery installation

The [installation study](https://github.com/messlem99/communitysim/wiki/Campus-battery) documents the measurement boundary, three-phase power reconstruction, and all twelve plateau assessments. Ten windows meet the 25 kW error limit. Both windows of the 500 kW charging capture exceed the limit, including a 47.12 kW error in the late window.

## Balanced feeder reference

The [numerical verification](https://github.com/messlem99/communitysim/wiki/Feeder-verification) compares three standard feeders with pandapower. It includes load scaling, slack voltage changes, remote injections, and net export. Closed-form star networks and annual synthetic feeders test the numerical implementation and measure computational scaling.

---

← [Validation](https://github.com/messlem99/communitysim/wiki/Validation)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Campus battery](https://github.com/messlem99/communitysim/wiki/Campus-battery) →
