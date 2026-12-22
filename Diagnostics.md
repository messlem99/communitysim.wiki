[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Working with CommunitySim / 27

Start with the first interval in which the recorded behavior differs from the intended behavior. Later rows can contain the consequences of the first deviation. A low reserve at departure, for example, can originate in a missed charge several intervals earlier.

## Command delivery

Run `energy-workspace diagnose out/site.json` on a report produced by [the first simulation](https://github.com/messlem99/communitysim/wiki/First-simulation). For an unsuccessful study, substitute its report path. Inspect the original rows alongside the diagnosis. A measurement and a command travel in opposite directions, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/diagnosis-portrait.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/diagnosis.svg" width="100%" alt="The controller sends a command through the gateway to equipment. A sampled measurement travels through the gateway to the controller.">
</picture>

**Figure 1.** Command delivery and observation at the supervisory interface.

Use the first missing or unexpected record to choose a check, as Table 1 specifies.

**Table 1.** Evidence for one decision and its subsequent delivery.

| Record: Inspection |
| --- |
| `controller_due`<br>Check cadence and the interval index before expecting a new request. |
| `observation`<br>Read quality, sample time and availability. Match each forecast to its issue time. |
| `requests`<br>Check the controller alias, units, sign and decision conditions. |
| `command_events`<br>Match the issue index to delivery, supersession or an offline event. |
| `delivered`<br>Look at the destination equipment port at arrival, including delayed arrivals. |
| `active`<br>Check whether a previous setpoint remains in force. |
| `equipment_inputs`<br>Compare the local request with availability and the interval limits. |
| `signals`<br>Compare applied power, end state and signed contributions behind the meter. |

An empty delivery record can coexist with a nonzero active command. Reconstruct the issue and expiry times before interpreting that row. A valid zero-power instruction also differs from the absence of an instruction.

## Missing samples and clocks

Check the UTC offset on the experiment start and each CSV timestamp. A local clock that repeats an hour during a daylight-saving transition needs explicit offsets to identify both instants. Check the duration of a sample before converting power to energy. A 15-minute average of 4 kW contributes 1 kWh.

A state residual that consistently leads the reference by one sample warrants an interval-boundary check. Match the first reported state with the first closing instant. Preserve the independent timestamps when examining a discrepancy. Shifting the reference to minimize the error changes the experiment.

## Service failures

If an external controller fails before its first decision, verify the endpoint and protocol version against the controller's start response. If the run stops later, retain the last completed index and the reported failure stage. Check the server's session log for the same run identifier. An offline simulated gateway and a failed HTTP transport require different remedies.

For a workspace job that appears incomplete, inspect its job status and archive before repeating it. A cancellation retains completed intervals. The missing future rows cannot contribute to a whole-run bill. If the browser displays only selected samples, open the exact range in the archive before concluding that data are absent.

## Reproducing a discrepancy

Record the source revision, Python version, exact command, input paths and configuration digest. Retain the smallest interval window that includes the preceding observation, the command issue, the expected response and the assessment deadline. Include any earlier command that remains active. For a stateful controller, keep the full input history needed to recreate the state at that window.

---

← [Commands and reports](https://github.com/messlem99/communitysim/wiki/Commands-and-reports)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Tests](https://github.com/messlem99/communitysim/wiki/Tests) →
