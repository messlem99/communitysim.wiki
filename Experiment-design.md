[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Energy and economics / 19

A controller study needs a claim precise enough to disprove. Consider the statement that dispatch reduces a household's energy cost while preserving its maximum import and its ability to respond to a later event. Each clause needs a different measurement. A smaller bill cannot establish either of the other two.

## Reference conditions

A useful reference describes what equipment would do without the proposed intervention. In the site example the reference issues no battery request. The battery starts with the same energy as the dispatched case. The load, photovoltaic production and communication outage also match. Both controllers face the same price and settlement period.

An idle reference in a different installation could still have a participant override or an active fallback. Inspect the equipment trace to establish the actual baseline. A controller name alone cannot identify the physical trajectory.

The [comparison interface](https://github.com/messlem99/communitysim/wiki/Python-API) checks that the resolved experiments agree. A study that varies an input deliberately, such as a tariff, needs separate paired comparisons at each tariff. The change in each pair then isolates the effect of replacing the controller under that price.

## Interpreting a peak

In the reference run the house draws 3 kW in all four intervals. The candidate reaches 3 kW only during the outage. The two peaks coincide, yet the duration at the peak differs, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/paired.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/paired-wide.svg" width="100%" alt="The reference draws 3 kW for the whole hour. The candidate reaches the same level only between minutes 30 and 45.">
</picture>

**Figure 1.** Home import at 15-minute resolution. Dashed line denotes idle storage and solid blue denotes scheduled discharge.

The candidate buys 1.75 kWh and the reference buys 3 kWh. Under a requirement of at most 3 kW, both pass. Under a requirement to reduce the maximum by at least 0.5 kW, the candidate fails. Under a requirement to spend at most one quarter-hour above 2.5 kW, only the candidate passes.

Specify the aggregation interval and inequality before evaluating the peak. A threshold of at least 2 kW counts two candidate intervals. A threshold strictly above 2 kW counts only one. Neither captures subinterval transients that the source profile already averaged away.

## End conditions

The candidate uses stored energy that the idle reference retains. If the battery must support a later event, a terminal energy requirement can matter more than the bill. A 3 kWh reserve at the end of the hour passes under idle operation and fails under the candidate, which retains about 2.611 kWh.

A terminal valuation and a hard reserve serve different engineering purposes. A valuation permits an unfavorable energy difference if the other benefits outweigh it. A hard requirement rejects a reserve shortfall at any price. For a restoration study, extend the experiment until the recovery deadline and include the actual cost and power of charging.

## Separating faults from acceptable changes

A detector that compares only total energy can miss a request sent to the wrong participant. A detector that rejects every departure from a reference schedule can reject a valid alternative that restores energy at a different time. Evaluate both fault detection and false positives against independently defined operating requirements.

For a routing experiment, move one request to the wrong endpoint while leaving the total requested power unchanged. Verify that the change occurred using the issued command or the destination input. Then assess the operational consequence using the affected meter, feeder branch or departure event.

A changed command can have no downstream consequence when both devices are already limited. Record the distinction between an exercised interface defect and a physical limit violation. The [supervisory study](https://github.com/messlem99/communitysim/wiki/Controller-verification) provides examples where branch current remained within limits despite incorrect reactive delivery.

## Acceptance evidence

Separate an execution error from an unfavorable physical result. A failed controller session can leave too few samples to establish comfort over a day. A completed heating run with a measured minimum below the limit establishes a violation. Interpreting both as the same failure obscures whether the model needs repair or the controller needs revision.

For repeatability, preserve the configuration and its resolved inputs alongside the controller version. Retain the timing convention and first offending sample for each criterion. A plot sampled for display may omit the exact point that determines a maximum or a response deadline. Use original archive rows for acceptance.

A credible extension to a new installation starts with a holdout period. Estimate parameters with one set of operating conditions, freeze the model and compare it with independent observations. A rule added after examining a failed event can explain that event. Evidence about future events requires a separate evaluation period.

---

← [Energy bill](https://github.com/messlem99/communitysim/wiki/Energy-bill)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[First simulation](https://github.com/messlem99/communitysim/wiki/First-simulation) →
