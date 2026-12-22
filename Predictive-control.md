[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Supervisory control / 14

A battery can earn a lower electricity bill by charging when energy is inexpensive and discharging when the price rises. Whether a particular charge is worthwhile depends on future demand, the opportunity to discharge and the value assigned to energy left at the end of the study.

CommunitySim's battery model predictive controller plans over a finite sequence of demand and price forecasts. At each decision it calculates a sequence of costs, issues the first action and uses the next available state to plan again. The physical installation can depart from the predicted path between decisions.

## A two-hour dispatch problem

Take a 4 kWh battery with 2 kWh initially stored, a 1 kW power bound and two one-hour intervals. The load is 1 kW throughout. The import price is 0.10 in the first hour and 0.40 in the second, in currency units per kWh. Exports earn zero. The terminal target is 2 kWh and the penalty is one currency unit per kWh of absolute deviation.

With four equal subdivisions the energy grid has five points, including zero and full capacity. From 2 kWh the controller can reach 1, 2 or 3 kWh in one hour. The low-price charge makes the high-price hour possible without grid purchases, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/lattice.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/lattice-wide.svg" width="100%" alt="The selected path starts at 2 kWh, reaches 3 after the low-price interval and returns to 2 after the high-price interval.">
</picture>

**Figure 1.** Reachable paths among the three central energy levels. Blue denotes the least-cost plan. The outer grid points at 0 and 4 kWh are omitted.

The idle plan costs 0.50. Charging at 1 kW makes the first grid purchase 2 kWh, costing 0.20. The second hour discharges at 1 kW and supplies the load exactly. Both plans end at the target. In this example the difference of 0.30 comes entirely from moving purchases across prices.

A third plan discharges immediately and remains idle in the expensive hour. The energy bill is 0.40 but the final state is 1 kWh. Its terminal penalty of 1 raises the objective to 1.40. A comparison that preserved only the energy bill would lose the reason the optimizer rejected that path.

## Backward calculation

Let $`e`$ denote the current stored energy, $`e'`$ a candidate next level and $`h`$ the interval length in hours. The planner converts the difference to a signed command $`p`$. Adding forecast load $`l`$ gives the predicted grid power $`g`$.

```math
p=(e'-e)/h,\qquad g=l+p
```

Only transitions within the power bound are considered. For a purchase price $`b`$ and an export price $`s`$, the predicted interval cost is

```math
c=h[b\max(g,0)+s\min(g,0)]
```

The negative part credits exports when the export price is positive. At the final boundary each energy level receives a cost equal to the terminal penalty rate multiplied by its absolute distance from the target. For every preceding level the controller chooses the smallest sum of current cost and cost remaining from the next level.

This backward calculation avoids enumerating complete schedules. For each stage and initial level the implementation examines the grid of possible successors. Doubling the number of levels approximately quadruples the number of candidate pairs per full stage. The first calculation uses the observed energy directly, even when it lies between grid points.

## State resolution and feasible movement

The grid spacing equals capacity divided by resolution. A 10 kWh battery with 20 subdivisions has 0.5 kWh spacing. A 1 kW command over 15 minutes moves at most 0.25 kWh in the planner. From an exact grid point the planner can remain there but cannot reach its neighbor.

With 4 subdivisions instead, spacing grows to 2.5 kWh. At an observed state of 1 kWh neither 0 nor 2.5 kWh is reachable in that step. The controller returns an explicit zero command and records `grid_resolution_limited`. This outcome differs from the case where staying at an existing grid point wins the cost comparison.

Inspect the debug record before interpreting zero dispatch as an economic choice. An incomplete forecast can also reduce the effective horizon. The controller reads matching load and price pairs starting at the decision time and stops at the first missing pair. A missing energy value or an empty usable forecast yields an empty command object. A previous active command may then persist under the [gateway rules](https://github.com/messlem99/communitysim/wiki/Communication-timing).

## Controller parameters

The forecast horizon limits how far the controller can see, while the energy grid limits which states it can reach, as Table 1 specifies.

**Table 1.** Built-in MPC parameters and defaults.

| Parameter: Meaning |
| --- |
| `capacity`<br>Required storage capacity in kWh |
| `power`<br>Required symmetric command limit in kW |
| `horizon`<br>1–48 forecast intervals, default 12 |
| `resolution`<br>4–60 subdivisions, default 30 |
| `target`<br>Desired final energy in kWh, default half capacity |
| `terminal_penalty`<br>Nonnegative cost per kWh of deviation, default 1 |
| `export_price`<br>Nonnegative credit per exported kWh, default 0 |

## Planning assumptions and realized cost

The planner uses an ideal energy transition. The equipment model applies its configured efficiencies and local limits. In the two-hour example, a 90% charging efficiency leaves 2.9 kWh after the first command. Delivering 1 kWh in the second hour at 90% discharge efficiency would then leave about 1.789 kWh. That calculation assumes both original commands are applied. Replanning with the measured state can select a different second command.

The planner's scalar export rate also differs from a community settlement with participant tariffs and shared-energy credits. Compare its reported objective with the realized bill only after reconciling those terms. The [implementation](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/control_design.py#L178) specifies the dispatch calculation. The [settlement equations](https://github.com/messlem99/communitysim/wiki/Settlement) define the economic quantities recorded after execution.

---

← [Controller design](https://github.com/messlem99/communitysim/wiki/Controller-design)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Controller integration](https://github.com/messlem99/communitysim/wiki/Controller-integration) →
