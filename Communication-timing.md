[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Foundations / 05

A controller can issue a valid request that never reaches a device. A device can also keep applying a command after the controller loses contact. The two outcomes depend on when the route changes state and on how long a delivered command remains active.

## Lifetime of a setpoint

Let a controller issue a command at 0 seconds on a 10-second grid. The communication delay is one interval and the expiry is two intervals. The command reaches the device at 10 seconds. Its lifetime starts at delivery. It is active for the intervals starting at 10 and 20 seconds, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/lifetime.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/lifetime-wide.svg" width="100%" alt="A command issued at zero arrives at ten seconds. It remains active through a ten-second outage and expires at thirty seconds.">
</picture>

**Figure 1.** One command with a 10-second delay and 20-second lifetime. Issue and delivery occupy their event rows. The route is offline during seconds 20–30.

The outage starts after delivery. At 20 seconds there is no new delivery, yet the equipment still has an active setpoint. At 30 seconds the route returns and the prior setpoint expires. In the absence of a replacement the equipment input uses its configured fallback.

Move the outage one interval earlier. The message now reaches an unavailable path at 10 seconds. The command event records an offline delivery. It never becomes active and the runtime does not retry it automatically. Moving the outage to the initial decision instead prevents the message from entering the queue.

## Multiple paths

The experiment-wide gateway flag acts as a master enable. A named gateway can impose its own availability, and a channel can impose a further restriction. An available channel cannot reopen a disabled parent gateway.

For command delay the engine first checks the channel override, then the named gateway's scenario settings. The default route can take its delay from the common scenario series. A named route otherwise uses its configured installation delay. The controller's decision period determines when an issue is possible. It does not change the duration represented by one delay step.

## Reordered messages

Suppose request A is issued at step zero with a delay of three steps. Request B is issued at step one with no delay. Both target the same channel and all routes remain available. The ordering policy determines the final setpoint, as Table 1 specifies.

**Table 1.** Arrival of two commands with different transport delays. Expiry exceeds the observation window.

| Policy | Applied commands |
| --- | --- |
| Arrival | B applies at step one. A replaces it at step three. |
| Latest | B applies at step one. A arrives at step three and is recorded as superseded. |
| First in, first out | Both reach step three in issue order. B is the final command for that step. |

An interval has one equipment evaluation for the accepted operating point. Two successful delivery events in the same interval need not produce two successive physical responses. Inspect the event list for message history and the active input for the value used by the equipment.

## Telemetry and controller transport

A measurement has a sample time and an availability time. Under delivery-only availability, a device can retain a value sampled during an interruption and expose it when delivery is due. Requiring both acquisition and delivery to be online discards samples acquired while communication was unavailable.

Receiving an old sample can be legitimate. A controller that requires fresh data should compare its decision time with the acquisition time. The arrival timestamp alone understates age when telemetry is delayed.

For an external controller, the HTTP session adds another decision. With gateway-dependent transport, the simulator skips step messages while the selected transport path is unavailable. With continuous transport the controller can still execute and see unavailable telemetry. A controller that advances an internal counter once per call can behave differently under these two policies even if the device sees identical outages.

## Evidence at recovery

At the first interval after reconnection, distinguish a new observation, a new command and resumed equipment output. They can occur on different steps. A test of recovered measurement quality establishes only the first event. A requirement for restored service needs an equipment response or a relevant meter signal with its own deadline.

The [response assessment](https://github.com/messlem99/communitysim/wiki/Tests#response-deadlines) accepts event and observation timestamps. For a state measured at interval end, an observation in the same row as the trigger may still be one complete interval later in physical time.

---

← [Time and feedback](https://github.com/messlem99/communitysim/wiki/Time-and-feedback)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Battery operation](https://github.com/messlem99/communitysim/wiki/Battery-operation) →
