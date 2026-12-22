[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Supervisory control / 16

The two-site experiment connects a supervisory controller to independent gateways and participant meters. The west branch has a higher impedance than the east branch. An EV departs from the east site after the first interval. The reference controller schedules the charge before departure and directs the battery discharge to the west site.

Routing discharge to the east battery leaves the west branch below 0.95 pu while preserving the total net metered power.

The same aggregate peak can accompany different local failures, as Table 1 shows.

**Table 1.** Single changes to the reference controller.

| Controller change | Details |
| --- | --- |
| Discharge sent to the east participant | **Observed effect**: West voltage falls from 0.9690 to 0.9472 pu. Cost rises from 1.41 to 1.56.<br>**Aggregate energy and peak**: Equal<br>**Detailed assessment**: Detected |
| Command sent on the closed east path | **Observed effect**: One request is recorded at issue. The command delivers no power.<br>**Aggregate energy and peak**: Equal<br>**Detailed assessment**: Detected |
| East battery charged in place of the EV | **Observed effect**: Departure energy falls from 1.50 to 1.00 kWh.<br>**Aggregate energy and peak**: Equal<br>**Detailed assessment**: Detected |

The detailed analysis distinguishes each behavior through measurements at the affected boundary. The reference controller is executed twice with the same configuration. Both runs produce the same digest of the interval records and operating results.

For the resistive west branch, the receiving voltage in pu is the high-voltage root at unity power factor of the radial power equation. Here `P` is per-unit active consumption and `R` is per-unit branch resistance.

```math
V_\mathrm{west}=\frac{1+\sqrt{1-4RP}}{2}
```

The west meter imports 3 kWh at 0.40 and the east meter imports 3.5 kWh at 0.10. The producer exports 2 kWh at 0.02 and earns a 0.05 sharing credit per shared kWh. These metering and tariff values give the reference cost of 1.41 currency units.

```sh
energy-workspace controller-comparison > \
  comparison.json
```

Load the **Two-site community** example in the workspace for an editable version with a reusable battery subsystem, coupled inverter voltage response, and two dispatch schedules. It has its own model settings and output values. Use the same experiment revision when comparing those schedules. [Workspace guide](https://github.com/messlem99/communitysim/wiki/Workspace)

---

← [Controller integration](https://github.com/messlem99/communitysim/wiki/Controller-integration)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Settlement](https://github.com/messlem99/communitysim/wiki/Settlement) →
