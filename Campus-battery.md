[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Field studies / 34

This study compares supervised active-power setpoints with measured AC power for the battery energy storage system connected to the EPFL campus 20 kV distribution network. The public dataset contains five setpoint changes and an idle capture. Results cover the AC side of the battery transformer and the stated operating points. [Measurement setup and data files](https://github.com/DESL-EPFL/Point-on-wave-Data-of-EPFL-campus-Distribution-Network/tree/048fe92d4a58fd728d7b41c8a084f52a7b09b96e)

## Installation and signals

The source describes a 560 kWh lithium titanate battery with nine DC racks, a four-quadrant 720 kVA converter, and a 0.3/21 kV, 630 kVA transformer. A workstation issues active and reactive setpoints to the converter over Modbus TCP. Voltage is measured at the campus substation busbar. Current is measured on the branch that connects the battery transformer. The measured branch power therefore represents the AC connection, which includes the effect of the transformer. [Experimental setup](https://github.com/DESL-EPFL/Point-on-wave-Data-of-EPFL-campus-Distribution-Network/tree/048fe92d4a58fd728d7b41c8a084f52a7b09b96e#the-experimental-setup)

The scaling factors and observation windows determine the reference power, as Table 1 specifies.

**Table 1.** Acquisition and comparison settings.

| Quantity | Value used |
| --- | --- |
| Signals | `V1`, `V2`, `V3` and `ic1`, `ic2`, `ic3` |
| Publisher's transducer multipliers | 3,500 for voltage and 3.1 for battery-branch current |
| Sample spacing and capture length | 20 μs and 2 s, giving 100,000 samples per channel |
| Power averaging | Non-overlapping 1,000-sample windows at nominal 50 Hz |
| Assessment windows | $`[0.10, 0.30)`$ s and $`[1.80, 2.00)`$ s from each capture start |
| Setpoint range | From −500 to +500 kW in the simulator's import-positive convention |
| Comparison rule | Absolute error of at most 25 kW per window, equal to 5% of the largest commanded magnitude |

## Reconstruct measured active power

The voltage and current channels come from different points in the substation, as Figure 1 illustrates. The power calculation pairs simultaneous signals before averaging. Equal sample counts per complete cycle allow equal weighting of the cycle means.

<picture>
  <source media="(max-width: 490px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/substation.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/substation-wide.svg" width="100%" alt="Voltage is measured at the campus bus and current on the transformer branch feeding the converter and battery.">
</picture>

**Figure 1.** AC measurement boundary at the campus substation. Blue instruments denote phase voltage and branch current channels.

With recorded phase voltages $`v_{\phi,n}`$ and branch currents $`i_{\phi,n}`$, the simulator's import-positive measured power in window $`W`$ is

```math
\bar P_W=-\frac{3500\cdot3.1}{1000|W|}\sum_{n\in W}\sum_{\phi=1}^{3} v_{\phi,n} i_{\phi,n}.
```

The publisher uses positive power for injection. The leading minus sign converts the synchronized waveform product to positive power for import. The denominator converts watts to kW and takes the arithmetic mean. This calculation uses all three simultaneous waveform products, with no phase-balance assumption or fit to the setpoint outcomes.

The two 200 ms windows each contain ten nominal line cycles. A published before or after setpoint drives the corresponding simulator snapshot. The simple Battery model is configured with the stated 560 kWh capacity, a non-binding 50% initial energy and symmetric 500 kW limits at the test envelope. The default efficiencies of one keep energy bookkeeping neutral for these short snapshots. The model inputs are fixed by the study definitions. Waveform power is used solely in the assessment. The snapshots are indexed in one run for reporting convenience. Their simulator timestamps are synthetic indexes and have no relationship to command or measurement timestamps at EPFL.

The fixed 25 kW threshold defines agreement for this study. Manufacturer acceptance and statistical confidence would use separate criteria. The cycle range reported for each window describes short-window variability. Transducer accuracy classes are available in the source description, while a complete measurement uncertainty budget would also need calibration, phase, synchronization and aggregation contributions. [Transducer description](https://github.com/DESL-EPFL/Point-on-wave-Data-of-EPFL-campus-Distribution-Network/tree/048fe92d4a58fd728d7b41c8a084f52a7b09b96e#the-sensing-infrastructure) / [Reconstruction and assessment](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/field/epfl.py)

## Results

All power values are kW in the simulator's import-positive convention. In this convention negative values are battery export and positive values are battery import. Simulation output equals the specified endpoint in each window because energy constraints remain inactive. The signed error is simulation minus measurement.

Both samples outside the bound occur in the same charging capture, as Table 2 records.

**Table 2.** Endpoint comparisons in kW. Positive power denotes import.

| Capture, early → late setpoint | Details |
| --- | --- |
| Idle, 0 → 0 | **Early measured**: −11.91<br>**Late measured**: −14.37<br>**Early error**: +11.91<br>**Late error**: +14.37<br>**Windows within bound**: 2/2 |
| Discharge, 0 → −200 | **Early measured**: −24.03<br>**Late measured**: −222.66<br>**Early error**: +24.03<br>**Late error**: +22.66<br>**Windows within bound**: 2/2 |
| Charge, 0 → +200 | **Early measured**: +3.25<br>**Late measured**: +204.65<br>**Early error**: −3.25<br>**Late error**: −4.65<br>**Windows within bound**: 2/2 |
| Discharge, 0 → −500 | **Early measured**: +0.61<br>**Late measured**: −488.84<br>**Early error**: −0.61<br>**Late error**: −11.16<br>**Windows within bound**: 2/2 |
| Charge, 0 → +500 | **Early measured**: −26.54<br>**Late measured**: +452.88<br>**Early error**: **+26.54**<br>**Late error**: **+47.12**<br>**Windows within bound**: 0/2 |
| Reversal, +500 → −500 | **Early measured**: +477.65<br>**Late measured**: −505.49<br>**Early error**: +22.35<br>**Late error**: +5.49<br>**Windows within bound**: 2/2 |

For the 500 kW charging case, the late window has cycle averages of 451.84 to 454.49 kW. Their spread is much smaller than the 47.12 kW error of the ideal setpoint model in that window. The early zero-command window also shows a nonzero measured flow. These observations identify discrepancies at the branch boundary without assigning their cause to a particular device subsystem. The supplied records contain the endpoints and waveform sequence. Transition delay from command arrival, long-horizon energy, estimated state of charge, and protection behavior each need different observations.

## Reproduce

```sh
python -m pip install '.[validation]'
energy-workspace field epfl --output \
  out/epfl > epfl-summary.json
```

The runner fetches the six MATLAB files from the pinned revision and verifies their SHA-256 values before processing. It caches the source files under `out/epfl/sources`, exports the twelve snapshots and their independent assessment values to `out/epfl/epfl.json`, and writes the full run to `out/epfl/epfl-run.json`. The locally derived `epfl-cycle-power.csv` contains 600 consecutive nominal-cycle means, with capture-relative times. The expected process exit is 1 because two windows exceed the assessment limit. The repository retains the methodology, aggregate results, and reproducible analysis. The source waveform files and derived time series remain local. [Pinned source manifest](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/field/epfl.py) / [Reproduction workflow](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/.github/workflows/verify.yml)

---

← [Field cases](https://github.com/messlem99/communitysim/wiki/Field-cases)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Charging station](https://github.com/messlem99/communitysim/wiki/Charging-station) →
