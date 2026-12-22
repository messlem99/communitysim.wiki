[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Supervisory control / 15

## Independent controller

The peak-limiting controller runs in a separate process and communicates by HTTP. Start it in one terminal and run the paired experiment from the checkout in another.

```sh
energy-ems --port 3040
```

```sh
energy-workspace run examples/ems.json > \
  ems-run.json
```

Each run has an independent session. During the start event, the controller checks channel access and units. It then uses grid power, battery energy, and sample time to decide whether to request discharge. A measurement outside the configured age limit or with unavailable quality produces no request.

With fresh measurements and energy above the reserve threshold, the controller requests

```math
\begin{aligned}
P_{\mathrm{excess}}&=\max(0,P_{\mathrm{grid}}-P_{\mathrm{cap}}) \\
P_k^{\mathrm{req}}&=-\min(P_{\max}^{\mathrm{dis}},P_{\mathrm{excess}})
\end{aligned}
```

Here $`P_{\max}^{\mathrm{dis}}`$ and $`P_{\mathrm{cap}}`$ are in kW. The minus sign follows the simulator's discharge convention. The battery model applies its local limits to this request. [Controller implementation](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/ems/__main__.py) / [Battery limits](https://github.com/messlem99/communitysim/wiki/Equipment-models#battery-dispatch)

## Controller comparison

The example holds site load at 3 kW. The controller waits for a usable measurement, then requests 2 kW of discharge. During the gateway outage, the battery returns to its configured fallback and grid import rises to 3 kW. Discharge resumes after the outage, as Figure 1 illustrates. Stored energy ends at 4 kWh under EMS control and 5 kWh under the baseline.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/ems.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/ems-wide.svg" width="100%" alt="Energy holds at 5 kWh, drops to 4.5, holds during the outage and drops to 4.">
</picture>

**Figure 1.** External EMS battery trajectory. Gateway offline during minutes 30–45.

## HTTP lifecycle

Configure `controller.type` as `http`, specify the endpoint and controller version, and select protocol `"1"` for the session shown here.

A run begins with a binding check and ends with session cleanup, as Table 1 specifies.

**Table 1.** Protocol version 1 messages.

| Event | Interface |
| --- | --- |
| `start` | Passes the run identifier, signal manifest, gateway configuration and interval count. The controller replies with `{"ready": true}`. |
| `step` | Supplies the run identifier, interval, observations and forecasts. The reply contains a `commands` object keyed by writable signal name. |
| `end` | Reports execution status and completed intervals. The controller removes its session. |

The adapter supports a request timeout, HTTPS bearer authentication from a named environment variable, and loopback HTTP. With `transport: "gateway"` the simulator suppresses controller step calls during outages on the selected `transport_gateway`. The default path is `default`. The controller receives increasing step indices and can observe skipped indices after recovery. With `"always"` it continues calling the controller and reports unavailable telemetry. A transport failure produces a partial run report with failure stage and completed intervals. [HTTP adapter](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/controller.py#L23)

The optional Gymnasium interface uses the same simulator and declared EMS signals. The action space scales normalized commands to configured physical ranges. Its observation mask identifies available measurements. [Gymnasium adapter](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/gym.py)

## Registered controllers

Set `controller.type` to `registered` and `controller.id` to an entry in `controllers`. Each entry contains a `driver` and maps controller-local names to installation signals through `observations`, `actions`, and optional `forecasts`. At setup, the binding checks read and write access and exposes the selected signals under the local names. During each step, the driver receives those observations and forecasts, and the adapter translates its commands to the installation's writable signals. An undeclared command is rejected.

The configured driver can use a schedule, ordered threshold rules, HTTP, or a versioned Python adapter supplied by the caller. A trained callable can use the same normalized port ranges and observation ordering as its Gymnasium environment through `policy_adapter`. The built-in rule driver checks measurement quality, optionally checks sample age, and applies the first matching rule over the configured fallback commands. [Example configuration](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/examples/registered.json) / [Binding contract](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/registry.py) / [Policy adapter](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/gym.py)

## OpenEMS ESS endpoints

Run `energy-workspace openems examples/gateway.json examples/devices.json`. The loopback gateway exposes `ActivePower` and `Soc` and accepts integer watts through `SetActivePowerEquals`. Positive OpenEMS watts represent discharging. Negative simulator kW represent the same flow. Advance the simulated interval with a POST to `/simulation/step`. The test checks sign, scale, state of charge, and the HTTP status during an outage. [Gateway implementation](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/engine/openems.py) / [OpenEMS ESS contract](https://github.com/OpenEMS/openems/blob/c064665ac3ef3b0c07be957d17db352941f9db91/io.openems.edge.ess.api/src/io/openems/edge/ess/api/ManagedSymmetricEss.java)

---

← [Predictive control](https://github.com/messlem99/communitysim/wiki/Predictive-control)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Controller comparison](https://github.com/messlem99/communitysim/wiki/Controller-comparison) →
