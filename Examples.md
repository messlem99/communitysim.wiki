[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Working with CommunitySim / 23

Run these commands from the checkout after installing the package. The examples supply deterministic inputs for inspecting model behavior and verifying execution. The [field cases](https://github.com/messlem99/communitysim/wiki/Field-cases) identify their separate published sources and comparison methods.

The input file determines which behavior a run can expose, as Table 1 indicates.

**Table 1.** Bundled experiments and inspection targets.

| Configuration: What to inspect |
| --- |
| [`site.json`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/site.json) with [`profiles.csv`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/profiles.csv)<br>Two owners, PV generation, battery dispatch, and settlement |
| [`feedback.json`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/feedback.json)<br>A delay block makes the previous metered power available to the controller |
| [`heating.json`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/heating.json)<br>Forecast revision, a heating curtailment, and the recovery period |
| [`ems.json`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/ems.json)<br>Separate HTTP controller, gateway outage, and restored dispatch |
| [`gateway.json`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/gateway.json) with [`devices.json`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/devices.json)<br>Reading and writing the OpenEMS ESS channels |
| [`release.json`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/release.json) with [`controllers.json`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/controllers.json)<br>Defined controller comparisons and requirements |

## Site experiment

```sh
energy-workspace inspect examples/site.json
energy-workspace validate examples/site.json
energy-workspace run examples/site.json > \
  run.json
```

Inspect the typed interface before running the experiment. Use `run.json` to compare the battery's target, applied power, site power, and resulting stored energy. The [settlement guide](https://github.com/messlem99/communitysim/wiki/Settlement) explains how the interval energies enter the report.

## Curtailment and recovery

```sh
energy-workspace run examples/heating.json > \
  heating-run.json
```

Follow outdoor forecasts by issue time and compare the temperature and heating power across the curtailment. The configured comfort limit is violated, so the command returns status 1 and preserves the trajectory. The [thermal equations](https://github.com/messlem99/communitysim/wiki/Equipment-models#thermal-zone) explain the state changes.

## Release comparison

```sh
energy-workspace release \
  examples/release.json --jobs 2 --junit \
  release.xml > release.json
```

The release plan applies each named requirement to its configured run. Controller comparisons use the same resolved inputs and report differences in cost and terminal state. The [verification guide](https://github.com/messlem99/communitysim/wiki/Tests) defines how these checks are evaluated.

---

← [Configuration](https://github.com/messlem99/communitysim/wiki/Configuration)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Project records](https://github.com/messlem99/communitysim/wiki/Project-records) →
