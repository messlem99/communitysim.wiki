[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Foundations / 03

An installation defines meters, equipment instances, an optional feeder, and a set of named ports exposed to the energy management system (EMS). A separate experiment supplies initial operating conditions, time-series inputs, controller timing, and assessments. The compiler builds the execution order and returns a manifest used to bind and run the experiment.

## Site and signal connections

The site example exposes a battery request and a stored-energy measurement across the subsystem boundary, as Figure 1 illustrates. A gateway outage can interrupt these signals while the meter continues recording physical power.

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/signals-portrait.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/signals.svg" width="100%" alt="A request travels inward to the cell. The stored energy output travels outward to the EMS.">
</picture>

**Figure 1.** Battery subsystem interfaces in the site configuration.

A component declares numerical parameters, typed input and output ports, and an initial state. `signals` connects an output to an input of the same unit. The compiler orders these dependencies and checks that each input has a single writer. A delay block makes memory explicit. It presents its initial value during the first interval and samples its input after that interval has completed. Each subsystem instance retains its own physical state. The [`inspect`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/main.py) command prints the required scenario inputs, writable commands, readable telemetry, and execution order. [Component contract](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/models.py) / [Compiler](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/compiler.py#L96)

## Interval data

Use constants, arrays aligned to the base interval, or a CSV binding with `file` and `column`. A CSV binding resolves relative to the experiment file and uses a `time` column with ISO 8601 timestamps and UTC offsets. Power profiles represent interval averages in kW. An EV uses its arrival energy at connection and reports its departure energy immediately before departure. [Input compilation](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/scenario.py#L37)

A forecast record has `issued`, `target`, and `value` fields. At a decision time, the controller sees the most recent version of each target whose issue time has passed. The run preserves the forecast actually shown to the controller. [Forecast selection](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/scenario.py#L63)

## Execution order

Let $`t_k`$ denote the start of base interval $`k`$, $`\Delta t`$ the interval duration in seconds, and $`m`$ the controller period in base intervals. The runtime schedules controller decisions at

```math
t_{jm}=t_0+jm\Delta t,\qquad j=0,1,\ldots
```

At the start of interval $`k`$, telemetry includes completed samples that have become available through the gateway. The runtime calls the EMS when a decision is due, processes pending command deliveries, expires old commands, and evaluates the components in dependency order. It then calculates the metering and feeder outputs and updates the state of delay blocks. Each row has an interval start and end. A measurement record identifies its sample time and when it became available. [Runtime](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/runtime.py#L78)

The scenario can override the delivery delay at each issuing step. Commands issued or due for delivery while the gateway is offline are dropped. A setpoint already delivered remains active until its configured expiry. `warmup_steps` runs the model before the assessed operating period. `recovery_steps` marks the final portion of the run so settlement can report it separately. The Python simulation object can checkpoint component state, pending commands, and recorded history in process. [Scenario timing](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/scenario.py) / [Simulation state](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/runtime.py)

A decision can enter the queue before the resulting equipment output exists, as Figure 2 illustrates.

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/interval-portrait.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/interval.svg" width="100%" alt="Available observations feed the controller, whose request enters the command queue.">
</picture>

**Figure 2.** Order at a scheduled decision boundary.

## Engine modules

The implementation separates model evaluation from reporting, as Table 1 indicates.

**Table 1.** Engine modules by responsibility.

| Module | Responsibility |
| --- | --- |
| [`models.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/models.py), [`network.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/network.py) | Equipment state updates and balanced feeder calculation. See the [model equations](https://github.com/messlem99/communitysim/wiki/Equipment-models). |
| [`scenario.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/scenario.py), [`runtime.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/runtime.py) | Data binding, event order, signal timing, and trace generation. |
| [`controller.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/controller.py), [`openems.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/openems.py), [`gym.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/gym.py) | Controller sessions, the ESS gateway, and policy execution. See the [controller guide](https://github.com/messlem99/communitysim/wiki/Controller-integration). |
| [`settlement.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/settlement.py) | [Energy and cash-flow accounting](https://github.com/messlem99/communitysim/wiki/Settlement). |
| [`workflow.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/workflow.py), [`assessment.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/assessment.py), [`evidence.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/evidence.py) | Experiment execution, thresholds, trace errors, and independent reference checks. |
| [`release.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/release.py), [`batch.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/batch.py), [`campaign.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/campaign.py), [`reporting.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/reporting.py) | Parallel comparisons, controller mutation cases, and structured reports. |
| [`diagnosis.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/diagnosis.py), [`interop.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/interop.py), [`assistant.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/assistant.py) | Trace evidence, local MCP tools, and constrained draft changes. |
| [`figure.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/figure.py), [`api.py`](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/api.py) | Figure rendering and public Python entry points. |

Use the [examples](https://github.com/messlem99/communitysim/wiki/Examples) for executable installations and the [verification guide](https://github.com/messlem99/communitysim/wiki/Tests) for the corresponding checks.

## Streaming interval results

For long time series, instantiate `Simulation(experiment, retain_rows=False)` and consume each result from `advance` or `step`. The runtime preserves delayed telemetry up to its configured history window. The caller collects the metrics or stores the interval rows needed for later analysis. Use the retained execution path for built-in settlement, trace assessments, and complete run reports. See the [annual feeder measurements](https://github.com/messlem99/communitysim/wiki/Feeder-verification#annual-time-series-results).

---

← [Software architecture](https://github.com/messlem99/communitysim/wiki/Software-architecture)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Time and feedback](https://github.com/messlem99/communitysim/wiki/Time-and-feedback) →
