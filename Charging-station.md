[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Field studies / 35

The EPFL measurements cover two CCS plugs at a 172.5 kW charging station in southwestern Switzerland. The station shares capacity equally when both vehicles need at least half the available power, and transfers an unused share to the other vehicle. The model uses the published allocation and station rating, with no parameter fit. The replay covers all 44,640 minutes of May 2023 in the station's local time zone. [EPFL dataset and measurement definitions](https://github.com/DESL-EPFL/Level-3-EV-charging-dataset/tree/680bc3bb751f86a47db32a5641f09dcfa079caae)

When one vehicle needs only 40 kW, the other can receive the unused 46.25 kW from its share, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/allocation.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/allocation-wide.svg" width="100%" alt="The first allocation decreases once the second request exceeds 22.5 kW. Both limits reach 86.25 kW.">
</picture>

**Figure 1.** Station limit of 172.5 kW and first request of 150 kW. Red marks a second request of 40 kW.

The reference adds both monitored CCS channels. Other connector loads and the station mains fall outside this comparison.

The vehicle requests and connected sessions drive the simulation. The observed AC power is compared at one-minute intervals from a separate outcome file. Each plug uses a nonbinding energy accumulator so that uncertain vehicle capacity and initial state of charge cannot constrain the predicted power. The meter comparison treats each timestamp as the start of the corresponding one-minute sample. The study also evaluates only the minutes when at least one CCS session is connected, and the subset when both are connected. This keeps idle periods from dominating the charging verdict.

The monthly error includes idle minutes, as Table 1 shows.

**Table 1.** AC power errors in May 2023.

| Signal and operating period | Compared minutes | RMSE |
| --- | ---: | ---: |
| CCS1, all minutes | 44,640 | 5.54 kW |
| CCS2, all minutes | 44,640 | 3.76 kW |
| Combined CCS, all minutes | 44,640 | 6.76 kW |
| CCS1, connected | 2,723 | 22.43 kW |
| CCS2, connected | 2,327 | 16.45 kW |
| Combined CCS, either connected | 4,460 | 21.39 kW |
| Combined CCS, both connected | 590 | 22.57 kW |

The 10 kW screen is met for the calendar month and exceeded during charging. The largest combined-power error was 171.53 kW. At that sample, the model predicted 172.50 kW and the two recorded AC channels totaled 0.97 kW.

```sh
python -m pip install '.[validation]'
python -m field.charging_site --output \
  out/charging-site > charging-site.json
```

The runner validates the source hash and exports the simulation inputs, the outcomes, and the evidence manifest. It records a failed study screen with exit status 1. Use `energy-workspace evidence out/charging-site/window-1/evidence.json` to reproduce the interval-aligned comparison. The script report includes the additional operating-period screens. [Study implementation](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/field/charging_site.py)

## Startup timing on a held-out month

The allocator can delay charging after a new session begins and redistribute unused power to the other plug. The calibration evaluates a single shared delay from 0 to 240 seconds in 5-second increments. It selects the delay with the lowest squared error across the two AC channels in April 2023 when either plug is connected. The optimum is 85 seconds. June is evaluated separately with that fixed delay and with immediate startup, using the same vehicle requests in both runs.

The effect of startup timing depends on the connected population, as Table 2 records.

**Table 2.** June power residuals for two startup assumptions.

| June period | Details |
| --- | --- |
| All minutes | **Compared minutes**: 43,200<br>**Immediate startup**: 7.00 kW<br>**85-second startup**: 7.67 kW |
| Either plug connected | **Compared minutes**: 5,529<br>**Immediate startup**: 19.57 kW<br>**85-second startup**: 21.44 kW |
| Both plugs connected | **Compared minutes**: 592<br>**Immediate startup**: 19.31 kW<br>**85-second startup**: 17.80 kW |

The fixed delay improves prediction when both vehicles are connected and worsens prediction over all charging periods. Both configurations exceed the 10 kW screen during operation. The allocator's default remains immediate startup.

```sh
python -m field.charging_site --month 6 \
  --output out/charging-june-reference > \
  june-reference.json
python -m field.charging_site --calibrated \
  --output out/charging-june-calibrated > \
  june-calibrated.json
```

---

← [Campus battery](https://github.com/messlem99/communitysim/wiki/Campus-battery)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Closed loop studies](https://github.com/messlem99/communitysim/wiki/Closed-loop-studies) →
