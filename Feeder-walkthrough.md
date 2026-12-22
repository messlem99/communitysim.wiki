[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Equipment and networks / 11

A meter measures its participant's exchange. The slack bus supplies the residual active and reactive power needed to balance the entire feeder. The difference between the two boundaries becomes measurable even on a short feeder.

## Electrical connections

```sh
energy-workspace run examples/community.json \
  > out/community.json
```

Open [the community configuration](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/community.json). The west battery and west load share one meter. The east battery, load and electric vehicle share another. The photovoltaic producer connects at the slack bus, as Figure 1 illustrates. Its injection changes the exchange upstream of the slack bus without flowing through either outgoing branch as a separate load.

<img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/feeder.svg" width="100%" alt="Separate west and east resistive branches start at the slack bus. The PV meter sits at the slack bus.">

**Figure 1.** Community feeder. Each outgoing branch has zero reactance. The slack voltage is 1 per unit.

## Power balance

In the first interval the west meter imports 3 kW. The east meter imports 5 kW, including 2 kW of vehicle charging. The producer exports 2 kW. The sum is 6 kW. The feeder draws 6.121114 kW at the slack bus.

The west branch loses about 0.095861 kW. The east loses about 0.025253 kW. Adding these losses to 6 kW closes the balance within rounding. On a 10 kVA base, branch loss in kW equals the squared per-unit current magnitude multiplied by per-unit resistance and 10. The west branch carries less current, yet its resistance is ten times as large.

```python
import json
from pathlib import Path
from math import isclose

run = json.loads(Path("out/community.json").read_text())
for row in run["rows"]:
    s = row["signals"]
    p = sum(s[f"meter/{m}.power"] for m in ("west", "east", "pv"))
    loss = sum(s[f"branch/{b}.loss"] for b in ("west", "east"))
    assert isclose(s["grid/slack.power"], p + loss, abs_tol=1e-6)
```

## Voltage and control

The west voltage falls to about 0.96904 per unit while the east stays near 0.99497. The west inverter exchanges reactive power. The magnitude of branch current therefore depends on both components of complex power. Using active power alone in the current calculation introduces a discrepancy even with a purely resistive line.

A voltage-sensitive inverter draws its operating point from the same interval's voltage solution. The engine can evaluate the equipment more than once while solving for that voltage. Each evaluation starts with the same stored energy. Advancing the battery on every solver iteration would make its energy consumption depend on solver tolerance.

A protection input wired through a delay uses the preceding completed voltage. Its response can occur one step later. Keep that timing distinction when comparing the voltage recorded at a trip with the voltage that prompted the trip.

## Comparing studies

The [two-site controller comparison](https://github.com/messlem99/communitysim/wiki/Controller-comparison) has its own installation. The analytical voltage formula there assumes unity power factor on the resistive branch. The [feeder verification](https://github.com/messlem99/communitysim/wiki/Feeder-verification) compares the full complex solution with a separate solver. Neither study measures transient overvoltage or protection clearing time within a simulation step.

---

← [Equipment models](https://github.com/messlem99/communitysim/wiki/Equipment-models)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Comfort and recovery](https://github.com/messlem99/communitysim/wiki/Comfort-and-recovery) →
