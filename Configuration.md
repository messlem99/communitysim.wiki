[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Working with CommunitySim / 22

A saved experiment is a JSON object with `installation`, `experiment`, and optional `controller` and `controllers` entries. The compiler resolves model structure before the scenario binds its inputs. To inspect an unfamiliar configuration, start with the interface report.

```sh
energy-workspace inspect \
  examples/registered.json > interface.json
energy-workspace validate \
  examples/registered.json
```

## A two-interval installation

Create a file named `shop.json` in the checkout root. The shop buys electricity through a single meter. The lights draw 2 kW. Photovoltaic generation rises from 1 kW to 3 kW between the two intervals. A fixed load and a varying source are enough to test both directions of power flow.

```json
{
  "installation": {
    "meters": {"shop": "tenant"},
    "components": {
      "lights": {
        "type": "load",
        "meter": "shop"
      },
      "roof": {
        "type": "solar",
        "meter": "shop"
      }
    }
  },
  "experiment": {
    "start": "2026-06-01T10:00:00Z",
    "seconds": 900,
    "steps": 2,
    "inputs": {
      "lights.demand": 2,
      "roof.generation": [1, 3]
    },
    "tests": {
      "exchange": {
        "metric": "trace",
        "signal": "meter/shop.power",
        "expected": [1, -1],
        "max": 0.000001
      }
    }
  }
}
```

```sh
energy-workspace validate shop.json
energy-workspace run shop.json
```

Open the first row's `signals` object. The positive generation input of 1 kW appears as −1 kW at `roof.power` because the inverter supplies the shop. Adding the load leaves 1 kW of import. In the next interval the same addition gives −1 kW, or 1 kW of export.

A quarter-hour in each direction gives 0.25 kWh in each register. Signed energy sums to zero over the half hour. A test of the sum alone would also pass if the simulator reported zero in both intervals. The trace test compares each interval with its own expected value and reports a maximum absolute error of zero over two samples.

No tariff is defined, so the settlement entry is null. For an independent check, change only `roof.generation` to `[1, 2]` and run the file again. The second sample becomes zero, while the expected value remains −1 kW. The one-kilowatt error fails the trace bound. Restore the original generation profile for the two-direction experiment.

## Installation

The compiler resolves ownership and signal routing separately, as Table 1 details.

**Table 1.** Installation fields.

| Key: Contents |
| --- |
| `meters`<br>Map from meter ID to owner ID. Each power component identifies the meter at its AC boundary. |
| `components`<br>Map from instance ID to component type or subsystem, parameters, and a meter where required. |
| `subsystems`<br>Reusable definitions for component instances, signal links, and subsystem terminals. |
| `signals`<br>Map from destination port to source port. Units must agree. Each destination has a single source. |
| `expose`<br>Map from controller-facing name to `source` and `access`. Read access selects an output. Write access selects a command input. |
| `feeder`<br>Balanced radial network model, slack and base quantities, branches, and a bus binding for each meter. |

An equipment port is named by instance and terminal. For example, `battery.request` is a requested AC setpoint and `battery.power` is the AC power after local limits. A meter produces signed power and separate import and export quantities such as `meter/home.power`, `meter/home.import`, and `meter/home.export`. EMS names occupy a separate namespace and can be filtered and renamed by a controller registry entry. [Compiler](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/compiler.py) / [Component equations](https://github.com/messlem99/communitysim/wiki/Equipment-models)

## Time and availability

The experiment clock controls both decision frequency and availability, as Table 2 specifies.

**Table 2.** Timing fields in the experiment.

| Entry: Interpretation |
| --- |
| `start`<br>First interval start as an ISO 8601 timestamp with UTC offset |
| `seconds`, `steps`<br>Base-interval duration and interval count |
| `controller_period`<br>Number of base intervals between EMS decisions |
| `warmup_steps`, `recovery_steps`<br>Initial warm-up and final recovery windows used when interpreting an experiment |
| `gateway`<br>Common availability state as one value or a time series |
| `command_delay`<br>Delay from issuance to delivery in whole base intervals, as a scalar or series |
| `forecasts`<br>Forecast revisions keyed by the configured feed. Each record declares `issued`, `target`, and `value`. |

For a base interval from $`t_k`$ to $`t_{k+1}`$, the controller sees measurements whose availability time is at or before $`t_k`$. A completed-interval meter measurement represents the power over the interval. A state such as stored energy is sampled at the interval end. A forecast for a future target is visible at or after its issue time. [Scenario compiler](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/scenario.py) / [Runtime](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/runtime.py)

## Input series

Bind each externally driven port under `experiment.inputs`. Supply a constant, an array with one value per interval, or a CSV reference resolved relative to the experiment file.

```json
{
  "house.demand": {"file": "profiles.csv", "column": "demand_kw"},
  "pv.generation": 0,
  "battery.charge_limit": [2, 2, 1, 1]
}
```

The CSV uses a `time` column with timezone-aware timestamps aligned to the experiment intervals. Power samples describe the interval average for the named input. A complete four-step configuration demonstrates how recorded profiles, availability, participant behavior, and controller commands combine. [Site example](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/site.json) / [Profile file](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/profiles.csv)

## Controller registry

Register each controller with a `driver` and maps of local names to installation-facing `observations`, `actions`, and optional `forecasts`. Select one entry with `"controller": {"type": "registered", "id": "Scheduled"}`. The binding resolves access, units and command destinations before the experiment runs. [Registry example](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/registered.json) / [Controller guide](https://github.com/messlem99/communitysim/wiki/Controller-integration#registered-controllers)

## Assessment windows

An assessment names a metric, target signal or economic result, and bounds. A `window` of `[start, stop]` uses the half-open interval range $`[start, stop)`$. A trace reference is indexed on the experiment time grid. Its expected values are evidence for the assessment and do not drive the model.

For operational response, a trigger may have a deadline expressed in intervals or seconds. The seconds mode evaluates the timestamp attached to the event and the timestamp attached to the observed state. For financial comparisons, document the settlement period, rules, eligible meter set, and treatment of recovery and end-of-run state. [Assessment code](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/assessment.py) / [Settlement equations](https://github.com/messlem99/communitysim/wiki/Settlement)

## Compare runs

```sh
energy-workspace suite examples/site.json \
  examples/controllers.json --jobs 2 > \
  suite.json
python - <<'PYTHON'
import json
from pathlib import Path
runs = json.loads(Path("suite.json").read_text())
for name in ("reference", "candidate"):
    Path(name + ".json").write_text(json.dumps(runs[name]))
PYTHON
energy-workspace compare reference.json \
  candidate.json
```

The suite produces a map of controller ID to run report. Extract the two run reports you intend to compare. The comparison checks the resolved installation and experiment so that a change in the environment cannot be attributed to the controller. [Experiment workflow](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/workflow.py)

## Branch diagnostics

Set `installation.feeder.branch_outputs` to true to record current magnitude and active and reactive losses for each energized radial branch. The branch identifier is the downstream bus. Signals use `branch/<bus>.current` in per unit, `branch/<bus>.loss` in kW, and `branch/<bus>.reactive_loss` in kvar. The compiler declares these as interval-end outputs. Use the [feeder guide](https://github.com/messlem99/communitysim/wiki/Feeder-verification) for the electrical base, equations, and numerical tolerances.

## Gateway and channel timing

Declare each gateway in `installation.gateways` and select its name on each readable or writable entry in `installation.expose`. Omit the selection to use the default gateway. `delay`, `telemetry_delay` and `expiry` use the simulation tick as their unit. A read binding can override telemetry delay. In `experiment.gateways` and `experiment.channels`, supply per-tick `online` flags or `command_delay` values independently. Channel settings take precedence for command delay. The default experiment gateway availability acts as a master enable.

A late command can displace a newer one under the arrival policy, as Table 3 illustrates.

**Table 3.** Delivery order on a single channel.

| Command order: Behavior |
| --- |
| `arrival`<br>Apply valid commands in arrival order, including an older issue that arrives late. |
| `latest`<br>Discard an arriving command if a newer issue has already been applied on that channel. |
| `fifo`<br>Hold later issues behind earlier scheduled deliveries on the same channel. |

A delivery can fail when availability changes between issue and arrival. Each trace records delivery, supersession, and offline issues separately from equipment response.

## Voltage-dependent equipment

A `battery_inverter` or `inverter` accepts independent active and reactive requests. Its nameplate apparent power and priority select the feasible operating point. Bind a voltage-sensitive input to a feeder bus with `installation.voltage_inputs`, for example `{"inverter.voltage": "bus2"}`. The runtime evaluates configured volt/var responses and ZIP load fractions against the solved voltages. It iterates from the same interval-start component state until the configured voltage residual converges, then commits the state once. The feeder accepts `coupling_iterations`, `coupling_tolerance` and `coupling_relaxation` to configure the iteration. [Equipment equations](https://github.com/messlem99/communitysim/wiki/Equipment-models)

A read binding can set `telemetry_availability` to `"acquisition_and_delivery"` when an outage should leave a measurement gap after the route has recovered. Both the sampled interval and the delivery interval must be online. The default `"delivery"` models a device that retains its measurements during an interruption and can deliver them according to its configured delay. For an HTTP controller with `"transport": "gateway"`, `transport_gateway` selects the named path that controls step-message delivery. [Controller protocol](https://github.com/messlem99/communitysim/wiki/Controller-integration)

---

← [Workspace](https://github.com/messlem99/communitysim/wiki/Workspace)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Examples](https://github.com/messlem99/communitysim/wiki/Examples) →
