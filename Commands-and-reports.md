[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Working with CommunitySim / 26

The [simulation guide](https://github.com/messlem99/communitysim/wiki/Simulation-engine) explains how an installation is compiled and advanced. The [examples](https://github.com/messlem99/communitysim/wiki/Examples) provide configurations for local execution.

The output needed for an investigation determines the command, as Table 1 indicates.

**Table 1.** CLI examples from the checkout root.

| Command: Result |
| --- |
| `energy-workspace inspect examples/site.json`<br>Required inputs, equipment, signal units, and the EMS interface |
| `energy-workspace validate examples/site.json`<br>Validated experiment configuration and resolved interface |
| `energy-workspace run examples/site.json`<br>Run manifest, trajectories, terminal state, settlement, and assessment evidence |
| `energy-workspace suite examples/site.json examples/controllers.json --jobs 2`<br>Reports for multiple controllers on one experiment |
| `energy-workspace compare reference.json candidate.json`<br>Comparison eligibility, cost differences, and assessment verdicts |
| `energy-workspace release examples/release.json --junit release.xml`<br>Aggregate verdict with JSON and optional JUnit output |
| `energy-workspace diagnose run.json`<br>Recorded evidence for execution problems and unsuccessful assessments |
| `energy-workspace field leaf`<br>Measured cell pulse reproduction and per-pulse residuals |
| `energy-workspace field epfl --output out/epfl`<br>Pinned waveform reconstruction and independent AC power assessments |
| `python -m field.feeder --case all`<br>Balanced power flow comparison on 33-, 69-, and 141-bus networks |
| `energy-workspace evidence manifest.json`<br>Timestamp-aligned comparison with separately pinned field outcomes |
| `energy-workspace campaign --summary`<br>Results of the seven seeded controller defects |
| `energy-workspace mcp`<br>Local inspection, simulation, and comparison |

Exit status 0 indicates successful execution and passing assessed requirements. Status 1 reports a failed or inconclusive requirement. Status 2 indicates a configuration or execution error. An absent optional trigger produces `not_applicable`.

The optional `draft` command sends signal definitions and the requested change to the selected HTTPS endpoint. It reads the provider credential through `AI_API_KEY` and returns a validated configuration draft. Existing assessment identifiers are protected from replacement. Local MCP simulation tools accept embedded inputs and scheduled controllers. [Drafting interface](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/assistant.py) / [MCP tools](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/interop.py)

Use the [evidence guide](https://github.com/messlem99/communitysim/wiki/Validation) to choose a reference, comparison boundary, timing convention, and reporting threshold.

## Archived runs

```sh
energy-workspace run examples/site.json \
  --archive out/runs > report.json
```

The archived report carries an overview of the time series, an interval count and the run identifier. The run directory contains the complete `intervals.jsonl`, detailed `settlement.jsonl`, and the resolved `experiment.json`. Assessments run against the full timeline. From the results inspector, reopen a stored run, select an exact interval range to examine its original samples, or download the full records. Size the archive storage for the number of timestamps and recorded signals.

---

← [Python API](https://github.com/messlem99/communitysim/wiki/Python-API)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Diagnostics](https://github.com/messlem99/communitysim/wiki/Diagnostics) →
