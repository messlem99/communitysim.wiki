[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Verification and validation / 32

Every result is tied to a reference, a measurement or calculation boundary, an operating range, and a declared comparison rule. An automated test can verify that the implementation follows its equations. A measured experiment can estimate how closely those equations reproduce a specific device or installation. An integration test can show that a controller and simulator agree on signal values, timing, and session behavior. These are separate claims.

## Evidence by model and interface

The scope of a result depends on the independent quantity available for comparison, as Table 1 illustrates.

**Table 1.** Reference quantities and scope of inference.

| Claim: Details |
| --- |
| **Battery energy balance and power limits**<br>**Reference and boundary**: Analytical updates under signed AC requests, efficiencies, and energy bounds<br>**Result and interpretation**: Verifies the configured storage model's dispatch and interval accounting. [Tests](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/tests/test_engine.py) |
| **Measured battery installation power**<br>**Reference and boundary**: Six 20 kV waveform captures from the EPFL campus battery installation and the corresponding published setpoint endpoints<br>**Result and interpretation**: Ten of twelve plateau windows are within 25 kW. The largest error is 47.12 kW. The result applies to short AC setpoint tracking at the measurement boundary. [EPFL study](https://github.com/messlem99/communitysim/wiki/Campus-battery) |
| **Cell voltage under discharge pulses**<br>**Reference and boundary**: Independent measured terminal voltage on five held-out Nissan Leaf cell pulses at 25 °C<br>**Result and interpretation**: Pooled RMSE is 10.37 mV. Pulse 10 exceeds 20 mV RMSE, with a worst absolute residual of 36.56 mV. [Leaf study](https://github.com/messlem99/communitysim/wiki/Field-cases#nissan-leaf-cell) |
| **EV charge and departure**<br>**Reference and boundary**: Analytical energy change and a scheduled departure<br>**Result and interpretation**: Verifies energy accumulation and the recorded pre-departure state. [Tests](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/tests/test_engine.py) |
| **Thermal state update**<br>**Reference and boundary**: Analytic trajectory and equilibrium for fixed forcing in a single thermal zone<br>**Result and interpretation**: Verifies the specified thermal equation under constant inputs. [Tests](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/tests/test_engine.py) |
| **Balanced radial feeder**<br>**Reference and boundary**: Closed-form two-bus calculation and pandapower's independent Newton–Raphson comparison on 21 cases on 33-, 69-, and 141-bus feeders<br>**Result and interpretation**: Reference agreement for bus voltage magnitudes, slack power, branch currents, and losses. [Feeder study](https://github.com/messlem99/communitysim/wiki/Feeder-verification) |
| **Metering and settlement**<br>**Reference and boundary**: Hand-calculated imports, exports, tariffs, sharing, recovery cost, and terminal value<br>**Result and interpretation**: Verifies the stated calculation and cost boundaries. The Eigg study independently rebuilds published hourly model inputs and balances. [Settlement tests](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/tests/test_engine.py) / [Eigg study](https://github.com/messlem99/communitysim/wiki/Field-cases#isle-of-eigg) |
| **Offline transformation of measured power**<br>**Reference and boundary**: Observed feeder power and the published moving-average series for Daijiapu<br>**Result and interpretation**: Verifies reconstruction of the published series on a withheld time block. [Daijiapu study](https://github.com/messlem99/communitysim/wiki/Field-cases#daijiapu-microgrid) |
| **Controller assessment sensitivity**<br>**Reference and boundary**: Seven seeded divergences with paired runs and independently specified expected effects<br>**Result and interpretation**: All seven are detected in the defined scenarios. [Campaign](https://github.com/messlem99/communitysim/wiki/Evidence-qualification#controller-defect-campaign) |
| **Controller and gateway exchange**<br>**Reference and boundary**: Separate project-supplied HTTP controller and an OpenEMS ESS-compatible endpoint test<br>**Result and interpretation**: Verifies the tested session, sign and scale mapping, and specified outage behavior using local fixtures. [Protocol evidence](https://github.com/messlem99/communitysim/wiki/Controller-integration) / [Tests](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/tests/test_qualification.py) |

The equipment models describe the supervisory variables they expose. The measured EPFL study observes the AC connection, and the Leaf study observes a single cell's terminal voltage. Internal BMS decisions, state-of-charge estimation, manufacturer protections, site deployment, and an independently operated EMS require evidence at their own boundaries.

## Reference data and experiment design

1. **Declare what is being predicted.** Choose the physical variable, unit, sign, sensing boundary, and operating conditions. For example, an inverter request, a meter's observed import, and the change in stored energy are distinct quantities.
2. **Identify what drives the run.** Document initial conditions, commands, weather, unserved demand profiles, available equipment and scenario events. Store observed outcomes separately from run inputs. For Leaf, measured current drives the circuit and measured terminal voltage is the target. For EPFL, the published setpoint endpoints drive the simulation and reconstructed AC power is the target.
3. **Choose the comparison clock.** Record how the source timestamps relate to simulator intervals. Align measured state to the observation time of that state. Align average power to the same integration window and average before comparing when sources use different sampling rates.
4. **Fix the comparison criteria.** State the evaluation window, metric, limit, required coverage, and aggregation. If a criterion was selected as a study rule after the data became available, report its criteria as such. Avoid interpreting a project-defined engineering threshold as instrument uncertainty or contractual acceptance.
5. **Keep the assessment reproducible.** Pin the source revision and data hash. Retain the resolved configuration, initial conditions, analysis commands, software versions and outcomes including failed and inconclusive cases.

For a new dataset with recorded timestamps and independent reference columns, use an evidence manifest to check alignment, pin source files, and store the configured assessment separately from the outcomes. [Evidence manifest](https://github.com/messlem99/communitysim/wiki/Evidence-qualification#evidence-manifest)

## Metrics and denominators

Let $`r_i=\hat y_i-y_i`$ be the signed difference between the simulated and reference values at an aligned sample. The sign of $`r_i`$ follows the variable's declared convention. For $`N`$ samples, the common metrics are

```math
\begin{aligned}
\operatorname{bias}&=\frac{1}{N}\sum_{i=1}^{N}r_i, \\[0.25em]
\operatorname{MAE}&=\frac{1}{N}\sum_{i=1}^{N}|r_i|, \\[0.25em]
\operatorname{RMSE}&=\sqrt{\frac{1}{N}\sum_{i=1}^{N}r_i^2}, \\[0.25em]
e_{\max}&=\max_{1\leq i\leq N}|r_i|.
\end{aligned}
```

Pooled RMSE weights each included sample equally. A per-event criterion evaluates each event over its declared interval. This distinction matters for Leaf, where the pooled score satisfies the bound and pulse 10 fails its own criterion. In EPFL each window is a single reconstructed mean, with an absolute error in kW. The ten cycle averages used to form that mean describe one window, so they do not increase the number of independent operating events.

When a required value cannot be aligned or is unavailable, the qualification verdict is inconclusive. Record the missing timestamp or series so another run can reproduce the verdict. [Assessment reference](https://github.com/messlem99/communitysim/wiki/Tests#trace-assessments) / [Time semantics](https://github.com/messlem99/communitysim/wiki/Configuration#time-and-availability)

## Reproduction and artifacts

Reproduction requires the inputs and verdicts for the selected test, as Table 2 specifies.

**Table 2.** Commands and supporting records.

| Check: Details |
| --- |
| **Analytical and interface checks**<br>**Command**: `python -m unittest discover -s tests -v`<br>**Evidence to retain**: Python version, test names and verdicts |
| **Standard radial feeders**<br>**Command**: `python -m field.feeder --case all > feeder-reference.json`<br>**Evidence to retain**: Pinned case provenance, convergence, base quantities, branch and bus errors |
| **Analytical and scale checks**<br>**Command**: `python -m field.scale --buses 1000` and `python -m field.scale --buses 1000 --annual`<br>**Evidence to retain**: Closed-form discrepancies, annual interval count, runtime, peak RSS and aggregate energy |
| **EPFL**<br>**Command**: `energy-workspace field epfl --output out/epfl`<br>**Evidence to retain**: `epfl.json`, `epfl-run.json`, summary with source hashes, and the locally derived cycle averages |
| **Leaf**<br>**Command**: `energy-workspace field leaf --rebuild --output out/leaf`<br>**Evidence to retain**: Selected source and pulse split, fitted coefficients, per-pulse residuals |
| **Eigg**<br>**Command**: `energy-workspace field eigg --rebuild --output out/eigg`<br>**Evidence to retain**: Both demand reconstructions, complete hourly balance and source hashes |
| **Daijiapu**<br>**Command**: `energy-workspace field qiling --output out/qiling`<br>**Evidence to retain**: Filter selection and fixed calibration offset, held-out residuals |
| **Controller campaign**<br>**Command**: `energy-workspace campaign > campaign.json`<br>**Evidence to retain**: Reference and changed controller traces, detector, and expected effect |
| **Release example**<br>**Command**: `energy-workspace release examples/release.json --junit release.xml > release.json`<br>**Evidence to retain**: Scenario verdicts and JSON and JUnit results |

The report status and process exit code serve different purposes. A completed simulation can produce a failed requirement. EPFL, Leaf, and Eigg retain known discrepancies and return status 1 under their declared assessments. An execution or configuration error returns status 2. CI verifies that known negative results are preserved alongside the automated checks. [Commands and status](https://github.com/messlem99/communitysim/wiki/Commands-and-reports) / [Verification workflow](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/.github/workflows/verify.yml)

---

← [Feeder verification](https://github.com/messlem99/communitysim/wiki/Feeder-verification)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Field cases](https://github.com/messlem99/communitysim/wiki/Field-cases) →
