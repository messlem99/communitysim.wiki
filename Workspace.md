[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Working with CommunitySim / 21

Start `energy-workspace workspace` from the activated environment. Keep that process running and open `http://127.0.0.1:3000` in a browser on the same machine. On a remote development machine, use its authenticated port forwarding or browser session. Select **Two-site community** to follow a model from its electrical topology through controller dispatch and settlement. Alternatively, start with **New** and add a meter and equipment from the palette.

## Model construction

Select a component to inspect port units and timing. Drag an output to a compatible input, or select both in **Connections** and submit the connection. Completed meter or feeder measurements can feed deferred inputs. The compiler checks units and dependencies, including same-interval cycles. The **Hierarchy** selector opens the contents of a subsystem. A collapsed subsystem presents its declared ports.

In **Installation**, set the feeder base power and slack voltage, create branches, and connect each meter to a bus. Enter branch resistance and reactance in per unit. **Couple voltage** binds a compatible equipment input to the bus voltage calculated in the same interval. A deferred protection input receives the previous completed voltage through a signal connection.

Select one or more blocks in **Subsystem library** and export a named version. The package includes their internal connections and any referenced subsystem definitions. Import it into another project and instantiate the subsystem from the palette. The new instance supplies the meter for its electrical equipment. Inspect the package's public ports in the model graph.

## Data

Import a CSV under **Data** to see its columns and first twelve rows. Choose the destination signal, timestamp column, and value column. Scale the values and apply an offset to convert them into the destination unit. The workspace uses the explicit UTC offset on a sample when present. For timestamps without one, provide the source offset. Use explicit offsets in the file when offsets vary across the series.

Exact binding expects one value on each simulation timestamp. The hold and interpolation options fill gaps between source samples. Forecast binding preserves the issue time and target time, including multiple versions for one target. The controller sees only forecasts available at its decision time. Applied values are stored in the experiment, so they travel with its configuration on export. The data library remains available for rebinding profiles and configuring other experiments within the project.

## Projects and runs

Use **Projects** to name or duplicate the model. A project package carries the working copy, model layout, named revisions, and imported datasets to another browser. The working copy is saved in this browser. Save a named revision before changing topology, scenarios, or controller settings. Restoring a revision saves the previous working copy as a separate revision. Run submission saves a project revision and the server archives the exact submitted configuration, including the selected controller, alongside its resolved inputs, trace, and settlement ledger. CLI archives that resolve external CSV profiles also include a self-contained `replay.json`.

Use the settlement forms in **Scenario** to set default rates, participant tariffs, sharing eligibility, and bounds on signal or settlement outcomes. Use **Runs** to submit several controllers for one experiment, monitor each job, and reopen results. Active jobs reappear after a browser reload while the workspace server is running. A cancellation stops execution at an interval boundary and publishes the intervals already recorded. The archive identifies cancelled runs and retains their full available trace. Billing and experiment-wide assessments are calculated for completed runs.

Project export and run retrieval preserve different records, as Figure 1 illustrates. Keep both when handing an experiment to a colleague.

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/archive-portrait.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/archive.svg" width="100%" alt="Export a project from the browser and retrieve exact rows from the server archive.">
</picture>

**Figure 1.** Project portability and run storage.

## Results

Open a run and move the plot cursor to the interval of interest. **Diagnostic timeline** shows measurements and their timestamps, requested and delivered commands, active setpoints, recorded equipment and meter signals, and the billing period. Use **Load exact interval and settlement** to retrieve the period from the archive and inspect the associated sharing and flexibility results. When the report starts with a sampled overview, use **Inspect exact intervals** to open consecutive original rows.

For the same exercise from a terminal, run `energy-workspace run examples/community.json --archive out/runs`. [CLI and report formats](https://github.com/messlem99/communitysim/wiki/Commands-and-reports)

---

← [First simulation](https://github.com/messlem99/communitysim/wiki/First-simulation)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Configuration](https://github.com/messlem99/communitysim/wiki/Configuration) →
