[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Working with CommunitySim / 20

A household draws 3 kW for one hour. Its battery receives a schedule to discharge at 2 kW. The household still reaches 3 kW of grid import. The first experiment traces that peak to a communication outage and accounts for every kilowatt-hour in the bill.

## Installation

Use Python 3.11 or later. The commands use a POSIX shell and Python 3.12. Start in the [CommunitySim checkout](https://github.com/messlem99/communitysim). Keep the example JSON files alongside their CSV profiles. To obtain a fresh checkout with Git, run the following commands. Skip this step if the checkout is already present.

```sh
git clone https://github.com/messlem99/communitysim.git
cd communitysim
```

Create an isolated Python environment in the checkout root.

```sh
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -e .
python -m pip check
mkdir -p out
```

On Windows, run `py -3.12 -m venv .venv` and activate with `.venv\Scripts\Activate.ps1` in PowerShell. Create the output folder with `New-Item -ItemType Directory -Force out`. Use a UTF-8 output encoding when redirecting JSON.

The basic installation includes plotting. Install `python -m pip install -e '.[rl,validation]'` for Gymnasium, MATLAB files and Excel workbooks. Use a separate environment for the [pandapower reference](https://github.com/messlem99/communitysim/wiki/Feeder-verification). The bundled site experiment runs locally without a service or API key.

## Meter boundaries

Read the [site configuration](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/site.json) alongside the [four profile samples](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/profiles.csv). The resident owns the home meter. A producer owns the roof meter. The household battery can reduce the resident's import directly. Solar generation enters the sharing calculation through a separate export register, as Figure 1 illustrates.

<img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/meters.svg" width="100%" alt="Home AC bus with load and battery. Roof AC bus with photovoltaic generation only.">

**Figure 1.** Meter ownership in the site experiment. Each bus represents equipment behind one meter.

## Interface and inputs

```sh
energy-workspace inspect examples/site.json \
  > out/interface.json
energy-workspace validate examples/site.json \
  > out/validated.json
energy-workspace run examples/site.json > \
  out/site.json
```

Open the interface report and find `dispatch`. Write access lets the controller request battery power. The battery returns its stored energy through the read-only `energy` channel. The name `grid` refers to the home meter. Using it as total community demand would omit the producer.

Validation also resolves the four 900-second intervals. The start time of 10:00 at UTC+01:00 corresponds to 09:00 UTC. The report uses UTC, so compare instants before treating a one-hour difference as a missing row.

## Reading a run

Run the following in Python from the checkout.

```python
import json
from pathlib import Path

report = json.loads(Path("out/site.json").read_text())
assert report["status"] == "completed"
assert len(report["rows"]) == 4
for row in report["rows"]:
    signals = row["signals"]
    print(row["start"], row["command_events"][0]["status"],
          signals["battery/cell.power"], signals["meter/home.power"])
assert all(t["status"] == "passed" for t in report["tests"].values())
```

The household stays within the 3 kW bound even when the battery stops discharging, as Figure 2 illustrates. Each horizontal segment covers a quarter-hour. A point at the right boundary of a segment belongs to the next interval.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/dispatch.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/dispatch-wide.svg" width="100%" alt="Home import in consecutive intervals is 1, 2, 3 and 1 kW.">
</picture>

**Figure 2.** Home import under scheduled discharge. Elapsed time starts at 09:00 UTC.

The same schedule produces three distinct operating conditions, as Table 1 shows.

**Table 1.** Command evidence by interval start, UTC.

| Start | Cause of the observed power |
| --- | --- |
| 09:00 | The gateway delivers the request. The battery supplies the full 2 kW. |
| 09:15 | The discharge limit drops to 1 kW despite successful delivery. |
| 09:30 | The gateway is offline at issue. The previous command has expired. |
| 09:45 | The route reopens and the new request reaches the battery. |

At 09:15, increasing the magnitude of the request would leave the 1 kW limit in force. At 09:30, changing that limit would leave the gateway offline. The two interventions address different causes of lost discharge.

## Independent energy check

The battery supplies an average of 1.25 kW over the hour. Multiplying by the one-hour duration gives 1.25 kWh of AC energy. At 90% discharge efficiency the battery gives up 1.3889 kWh internally. Subtract that amount from its initial 4 kWh to obtain 2.6111 kWh. The house consumes 3 kWh, so its meter must register 1.75 kWh of import.

```python
from math import isclose

last = report["rows"][-1]["signals"]
assert isclose(last["battery/cell.energy"], 4 - 1.25 / 0.9)
bill = report["settlement"]["intervals"][0]
assert isclose(bill["meters"]["home"]["import"], 1.75)
assert isclose(bill["net_cost"], 0.1025)
```

The [billing calculation](https://github.com/messlem99/communitysim/wiki/Energy-bill) explains how the export register enters the last assertion. For an interactive run, open the [simulation workspace](https://github.com/messlem99/communitysim/wiki/Workspace) and select the two-site example. Its feeder and equipment differ from this case.

---

← [Experiment design](https://github.com/messlem99/communitysim/wiki/Experiment-design)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Workspace](https://github.com/messlem99/communitysim/wiki/Workspace) →
