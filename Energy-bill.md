[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Energy and economics / 18

The [site experiment](https://github.com/messlem99/communitysim/wiki/First-simulation) uses four physical intervals and one billing period. The home meter imports energy throughout the hour. The roof meter exports 2 kW continuously. A single net exchange of 0.25 kWh exported across both meters would discard the quantities needed for the two tariffs.

## Directional registers

Settlement starts with the power sum behind each meter. Separate registers retain import and export even when both occur within one billing period. The third interval contains more import than simultaneous export, as Figure 1 illustrates. Aggregating over the hour allows a surplus in another interval to enter the sharing calculation.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/registers.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/registers-wide.svg" width="100%" alt="Home imports exceed the export available for sharing in the third quarter-hour.">
</picture>

**Figure 1.** Home import by quarter-hour. Dashed blue denotes roof export. Orange marks import above concurrent export.

Over four intervals the roof exports 2 kWh. Eligible imports total 1.75 kWh. The smaller total sets the shared quantity at 1.75 kWh. The remaining 0.25 kWh earns the export tariff along with the rest of the production. The sharing payment is additional.

The owner charges and community credit enter the bill with different signs, as Table 1 records.

**Table 1.** One-hour cash flows in currency units. Rates apply per kWh.

| Entry / Calculation: Cost |
| --- |
| **Resident**<br>**Calculation**: 1.75 × 0.25<br>**Cost**: +0.4375 |
| **Producer**<br>**Calculation**: 2 × 0.08<br>**Cost**: −0.1600 |
| **Sharing**<br>**Calculation**: 1.75 × 0.10<br>**Cost**: −0.1750 |
| **Community**<br>**Calculation**: Sum<br>**Cost**: 0.1025 |

The report leaves `owner_sharing_credit` empty because the example supplies no allocation weights. Subtracting the whole credit from the resident's bill would introduce a distribution rule.

## Billing interval sensitivity

Change only the settlement interval to one step. The home imports 0.25, 0.50, 0.75 and 0.25 kWh. Each interval has 0.50 kWh available for sharing from the roof. In the third interval 0.25 kWh of import exceeds the available export. The shorter periods prevent unused exports in other intervals from covering it.

```python
from pathlib import Path
import json
from math import isclose
from engine.api import run

path = Path("examples/site.json")
config = json.loads(path.read_text())
hour = run(config, path.parent)
config["experiment"]["settlement"]["interval_steps"] = 1
quarter = run(config, path.parent)
assert [r["signals"] for r in hour["rows"]] == [
    r["signals"] for r in quarter["rows"]
]
ledger = quarter["settlement"]
assert isclose(sum(i["shared"] for i in ledger["intervals"]), 1.5)
assert isclose(ledger["net_cost"], 0.1275)
```

The additional cost of 0.025 equals 0.25 kWh multiplied by the sharing rate. A controller comparison requires equivalent resolved experiments. Here the accounting rule changed, so the calculation compares two tariffs directly.

## Storage at the horizon

The release example compares dispatch with an idle battery. Dispatch reduces cost by 0.2875 and ends with 1.3889 kWh less stored energy. At a hypothetical terminal valuation of 0.207 currency units per stored kWh, the lost reserve is worth the entire operating saving. This break-even price assumes a linear value for the stored energy and no other adjustments.

An explicit recovery period can answer a different operational question. Give both controllers the same demand, prices and charging opportunities after dispatch. Require each to restore the same reserve by the deadline. Include recovery purchases in the comparison. If a controller misses the reserve, retain that failure alongside the cost.

---

← [Settlement](https://github.com/messlem99/communitysim/wiki/Settlement)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Experiment design](https://github.com/messlem99/communitysim/wiki/Experiment-design) →
