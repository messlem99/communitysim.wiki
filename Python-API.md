[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Working with CommunitySim / 25

Use the [public Python interface](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/api.py) when a study varies a parameter, needs an independent assertion or combines several reports. Run Python from the checkout with the same virtual environment as the CLI.

## Paired dispatch experiment

A comparison has two inputs that need separate names. The experiment fixes the physical conditions and billing rules. Each controller supplies a dispatch policy. Keeping a single experiment object for both runs prevents accidental changes to input profiles. Compare the resulting peak and duration in [Experiment design](https://github.com/messlem99/communitysim/wiki/Experiment-design).

```python
import json
from pathlib import Path
from math import isclose
from engine.api import compare, run, suite, validate

folder = Path("examples")
config = json.loads((folder / "site.json").read_text())
drivers = json.loads((folder / "controllers.json").read_text())
model, experiment = validate(config, folder)
print(model.manifest()["ems"])
reports = suite(config, drivers, folder, jobs=1)
reference = reports["reference"]
candidate = reports["candidate"]
change = compare(reference, candidate)
assert isclose(change["net_cost_change"], -0.2875)
assert isclose(change["terminal_state_change"]["battery/cell.energy"],
               -1.25 / 0.9)
```

The second argument of `validate` and `run` is the directory for resolving profile paths. Point it at the folder containing the configuration. Reading the JSON into memory does not preserve the path of its source file.

`compare` subtracts the reference from the candidate. A negative cost change favors the candidate on the stated tariff. A negative change in stored energy means the candidate ends with less reserve. Preserve the two run reports because the difference alone cannot locate a command that failed to arrive.

## A controlled outage experiment

Keep the dispatch schedule fixed and restore the unavailable interval. Make a deep copy because the gateway array belongs to a nested object.

```python
from copy import deepcopy

restored = deepcopy(config)
restored["experiment"]["gateway"] = [1, 1, 1, 1]
result = run(restored, folder)
assert result["status"] == "completed"
print(result["tests"]["telemetry_recovery"])
assert result["rows"][2]["signals"]["meter/home.power"] == 1
```

The household now imports 1 kW in the third interval. The required recovery event never occurs, so the verdict is `inconclusive`. Inspect the printed verdict before treating this variant as a successful recovery trial. Comparing these signal values by index answers a scenario question. Passing the two different experiments to `compare` would violate its equivalence check.

## Reproducible archives

```python
archive = Path("out/runs")
report = run(config, folder, archive=archive)
directory = archive / report["run"]
with (directory / "intervals.jsonl").open() as stream:
    rows = [json.loads(line) for line in stream]
assert len(rows) == 4
print(directory)
```

Read one line at a time for long runs. The list here holds only four records. Record the run identifier with the configuration digest. A new execution gets its own run identifier even if the configuration stays identical.

## Local automation

Start `energy-workspace mcp` as a standard input and output service for a Model Context Protocol client. The [tool definitions](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/interop.py) accept an inline configuration for `inspect`, `validate` and `simulate`. For `counterfactual`, supply `config`, `reference` and `candidate`. For `diagnose`, supply the completed report or the available failure report.

Replace external profile references with their resolved values before submitting an inline configuration. Use the Python or CLI execution path for experiments that need the profile directory. Keep provider-assisted drafting separate from simulation. The [data handling guide](https://github.com/messlem99/communitysim/wiki/Project-records) describes what can leave the workspace.

---

← [Project records](https://github.com/messlem99/communitysim/wiki/Project-records)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Commands and reports](https://github.com/messlem99/communitysim/wiki/Commands-and-reports) →
