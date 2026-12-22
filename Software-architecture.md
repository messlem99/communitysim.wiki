[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Foundations / 02

A CommunitySim project can be edited in a browser, executed from a terminal or assembled in Python. These entry points differ in how they obtain inputs and how they present results. The engine is responsible for advancing the same physical models and evaluating the same assessment rules.

## Project, configuration and run

The workspace project contains information an engineer needs while designing a study, including the drawing layout, imported datasets and named revisions. The executable configuration identifies the installation, experiment and controller for a particular calculation. A run records one execution of that configuration.

A drawing can move a battery symbol without changing its electrical connection. Conversely, editing a controller binding can change the behavior of the system without moving any symbol. To reproduce a result, keep the submitted configuration and its resolved inputs. To continue editing the design, also keep the project package.

## Compilation

The [installation compiler](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/compiler.py) expands subsystem instances, resolves their public ports and builds a dependency order. A public name such as `dispatch` can resolve through a subsystem request to a specific battery input. Internal state belongs to the instance. Two batteries constructed from one subsystem definition can therefore hold different energies.

A connection specifies a destination and a source with compatible units. If a gain reads the current meter and directly changes a device behind that meter, the meter depends on the same action that depends on its reading. No ordering of those operations gives both inputs a value first. A delay resolves the dependency by supplying the previous completed sample. It also changes the dynamics of the control law.

A voltage-dependent device has a different physical interpretation. Its current and the feeder voltage represent a simultaneous operating point. The dedicated voltage coupling calculation iterates to find that point. Adding an artificial delay would replace that physical relationship with a sampled one.

## Resolving an experiment

The [scenario compiler](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/scenario.py) constructs a common time grid. A constant demand and a file with the same demand at every timestamp can give identical equipment inputs after resolution. The paths used to obtain those values and the values themselves answer different reproducibility questions.

The validation path also checks the controller bindings. A controller expecting a kWh observation cannot use a power channel expressed in kW as stored energy. A valid binding confirms that the channel is accessible with the required interface. A subsequent HTTP session can still fail, or a valid tariff can still make a particular schedule expensive.

## Execution and state

The [workflow](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/workflow.py) creates an execution identifier and starts the selected controller. Each interval begins with an observation. When the controller is due, its reply enters the communication model. Equipment receives active commands together with scenario inputs. After evaluation the runtime updates deferred signals, commits the new state and advances the clock.

A component output is meaningful at a particular stage of that sequence. For example, the battery energy in a completed row incorporates the power applied during the row. The controller that chose the request had access only to earlier observations. A training dataset that pairs the closing energy with the action as an input can give a learned policy information unavailable in operation.

At the end of a complete run the engine computes settlement and assessments. The experiment can finish with an unsuccessful requirement. If execution stops early, cancellation or an execution error identifies a different outcome. Partial rows can help locate the interruption, while a complete-period verdict would require the missing history.

## Identity and equivalence

Three identifiers coexist because repeating an experiment, changing a controller and changing a source profile are different operations, as Table 1 illustrates.

**Table 1.** Identifiers in a run report.

| Field: Scope |
| --- |
| `run`<br>One execution, with a new identifier on each invocation |
| `configuration_sha256`<br>Submitted configuration, including controller selection |
| `experiment`<br>Resolved installation, inputs, time grid and assessment conditions used for comparison |

For example, editing a CSV file in place can leave the submitted path unchanged while changing the resolved demand. Retaining only a configuration identifier would then miss the difference. Conversely, changing only a scheduled action can change the configuration while preserving the experiment. That is the intended condition for a paired controller comparison.

A controller endpoint can change implementation without changing its URL. Keep the controller release, model artifact and any independent state needed by the service with the study record. Matching resolved experiments alone cannot establish that an external service returned the same actions.

## Archive sampling

The [archive writer](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/archive.py) stores each interval in a line-oriented file and records offsets for direct retrieval. The overview in the report contains at most 900 rows. For an installation with many outputs the budget can reduce that count further. The writer selects positions across the run and retains the original indices. Selection by position can omit an extreme value between samples.

Consider a run of 1,801 one-minute intervals with a 2 kW shop load and no solar production. The second interval draws 6 kW. A 4 kW maximum-import test fails at 10:01 UTC for a run beginning at 10:00 UTC. The overview starts with indices 0, 2, 4 and 6. The one-minute violation falls between the first two selected positions, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/sampling.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/sampling-wide.svg" width="100%" alt="The original power reaches 6 kW during minute one. The overview retains even indices in this window and records only 2 kW.">
</picture>

**Figure 1.** First six minutes of an archived load experiment. Blue denotes original power, green dots denote selected samples and the dashed line denotes the acceptance limit.

The maximum of the 900 overview rows is 2 kW. The assessment uses all 1,801 samples and reports 6 kW. Opening the original interval identified by the evidence reconciles the results. Reconstructing the omitted row by linear interpolation would erase the violation.

## Choosing an execution mode

For a short interactive calculation, retaining all rows allows direct Python inspection. For a long experiment that requires later investigation, the archive supports both compact overviews and retrieval of original intervals. The built-in settlement path can use the archive journal. A custom settlement contract requires the retained execution path.

For repeated numerical studies, the streaming interface lets a caller consume each row and accumulate a statistic such as maximum voltage deviation. The caller must retain any other evidence required later. Keeping only a maximum cannot recover how long an excursion lasted or which command preceded it.

The [simulation engine](https://github.com/messlem99/communitysim/wiki/Simulation-engine) describes the interval contract and module responsibilities. The [Python API](https://github.com/messlem99/communitysim/wiki/Python-API) gives complete examples of paired execution and archive access.

---

← [System boundaries](https://github.com/messlem99/communitysim/wiki/System-boundaries)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Simulation engine](https://github.com/messlem99/communitysim/wiki/Simulation-engine) →
