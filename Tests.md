[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Verification and validation / 28

Run the verification suite from the checkout.

```sh
python -m unittest discover -s tests -v
```

The suite verifies behavior at the component, experiment, and interface levels. The [workflow](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/.github/workflows/verify.yml) runs it on Python 3.11, 3.12, and 3.13 and publishes example release and controller campaign reports.

Each behavior has a corresponding reference calculation or interface check, as Table 1 lists.

**Table 1.** Verification boundaries.

| Check | Reference |
| --- | --- |
| Battery and EV | Independently calculated interval energy updates and state bounds under signed requests and charger limits |
| Thermal dynamics | The analytic temperature trajectory under fixed forcing and the equilibrium condition |
| Radial feeder | A closed-form two-bus case in the suite and a separate [33-bus solver comparison](https://github.com/messlem99/communitysim/wiki/Field-cases#balanced-feeder-reference) |
| Metering and settlement | Hand-calculated tariffs, sharing, throughput cost, recovery cost, and terminal value |
| Timing and interfaces | Forecast availability, delayed command delivery, distinct observation timestamps, and loopback HTTP session evidence |
| Field evidence | SHA-pinned inputs, disjoint recorded outcomes, timestamp alignment, and independent residual assessment. See the [EPFL installation study](https://github.com/messlem99/communitysim/wiki/Campus-battery) for a waveform-derived comparison. |
| Reports and figures | Exported file signatures, raster width, embedded PDF fonts, and structured release verdicts |

The unit and integration checks are in [`test_engine.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/tests/test_engine.py), [`test_inspector.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/tests/test_inspector.py), and [`test_qualification.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/tests/test_qualification.py). [`test_field.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/tests/test_field.py) checks the packaged study balance and preserves the reported planning-input discrepancy. The [field catalog](https://github.com/messlem99/communitysim/wiki/Field-cases) documents the measured samples and comparison windows.

## Trace assessments

For $`N`$ aligned samples with simulated values $`\hat y_i`$ and reference values $`y_i`$, the root mean square error is

```math
\mathrm{RMSE}=\sqrt{\frac{1}{N}\sum_{i=1}^{N}(\hat y_i-y_i)^2}.
```

The trace assessment also supports mean absolute and maximum absolute error. It reports the aggregate verdict, the interval start for the largest residual (`worst_sample`), and the actual observation time (`observed_at`). An interval-end state uses the end of its interval. A delayed EMS measurement retains its acquisition timestamp. A required observation that is unavailable produces an inconclusive verdict. For response tests, set a binary trigger and response, and choose a deadline in intervals or seconds. The seconds mode evaluates declared event and observation timestamps. [Assessment implementation](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/assessment.py#L159)

The [controller campaign](https://github.com/messlem99/communitysim/wiki/Evidence-qualification#controller-defect-campaign) uses seven seeded defects with independently stated outcomes. Run `energy-workspace campaign --summary` for the compact result, or omit `--summary` to retain the paired trajectories.

The [evidence matrix](https://github.com/messlem99/communitysim/wiki/Validation) distinguishes analytical checks, independent solvers, field measurements, and interface tests.

## Response deadlines

A response exactly at the deadline meets the timing bound, as Figure 1 illustrates. For a required trigger that never occurs, the run cannot establish the response time. In the [gateway experiment](https://github.com/messlem99/communitysim/wiki/Python-API), restoring every interval produces an inconclusive verdict for this reason.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/deadline.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/deadline-wide.svg" width="100%" alt="A trigger occurs at 10 seconds. A response at 30 seconds meets the limit and a response at 40 seconds misses it.">
</picture>

**Figure 1.** Two alternative responses to the same rising edge. Start timestamps and a 20-second deadline.

---

← [Diagnostics](https://github.com/messlem99/communitysim/wiki/Diagnostics)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Evidence qualification](https://github.com/messlem99/communitysim/wiki/Evidence-qualification) →
