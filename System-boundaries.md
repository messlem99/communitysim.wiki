[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Foundations / 01

A power value acquires its meaning from the surface across which energy passes. At a house the meter measures exchange with the supply. Inside the house the appliance circuit can draw more than the meter records because a local battery supplies part of the load. At the feeder head the utility sees other participants and the energy dissipated in the lines.

## Power conventions

CommunitySim uses positive active power for consumption at an AC boundary. A charging battery adds demand. A discharging battery supplies part of the demand and has negative power. Photovoltaic generation enters the scenario as a positive available production value. The solar model converts that input to a negative AC contribution.

The distinction affects data preparation. Suppose a production meter exports a file in which 2 kW of solar production appears as −2. A profile for the solar generation input must first convert that reading to a positive production magnitude. If the file contains only net site exchange, changing its sign cannot recover the missing load and production separately.

At meter level, opposing flows cancel before the engine separates import and export. The same equipment connected across two meters produces two directional registers. With 3 kW of load and 2 kW of solar production, the registers depend on the meter arrangement, as Table 1 illustrates.

**Table 1.** Interval registers with identical equipment powers and no line losses.

| Meters | In (kWh) | Out (kWh) |
| --- | ---: | ---: |
| Shared | 0.25 | 0 |
| Separate | 0.75 | 0.50 |

Both arrangements have the same signed energy. If the import price exceeds the export price, separate metering costs more before any sharing credit. The difference equals 0.50 kWh times the spread between those prices.

## Three descriptions of an installation

The **electrical network** tells the solver where current flows. An equipment instance contributes at a named meter. A meter belongs to a feeder bus when the experiment includes a network. Meters on the same bus share its voltage, even if they belong to different participants.

The **signal connections** tell the engine which values a component needs. A gain block may read a delayed meter value and write a battery request. The wire that carries the numerical request contributes no electrical power. Conversely, an electrical connection to a bus gives the controller no automatic access to its voltage.

The **settlement rules** identify the parties entitled to charges and credits. Two owners can share an accounting benefit without sharing a local bus. The definition of shared energy uses eligible meter totals. It makes no claim about the physical path of a particular unit of energy.

One practical test of a model is to move a meter to a different owner. With unchanged controller inputs and electrical connections, the circuit solution should remain unchanged. The owner totals can change. Moving a device to another feeder bus, by contrast, can change both voltage and loss. A voltage-sensitive device may then draw a different power.

## State, output and observation

The physical model retains the quantities it needs to advance. A battery carries energy forward. A thermostat also remembers whether heating demand was active. At the same room temperature inside the deadband, a thermostat warming the room can remain on while one cooling toward the lower threshold stays off.

A recorded output is a quantity the model publishes for an interval. An observation contains the subset available to a particular controller, after channel bindings and timing rules. The recorded history can contain the actual battery power during an outage even when the controller receives no contemporaneous reading. Evaluating a policy with every recorded output would change its information set.

A measurement also has a support interval. A 2 kW average over one quarter-hour represents 0.5 kWh. A stored-energy value of 2 kWh at the closing instant describes a state. Summing those state values across the day would count the same stored energy repeatedly.

## Model resolution

Suppose a device imports 4 kW for the first half of a 30-minute period and exports 4 kW for the second half. Two 15-minute samples preserve 1 kWh in each direction. One 30-minute average gives zero. The choice of sampling interval changes tariff calculations and the peak even though signed energy agrees.

The same problem arises before nonlinear operations. Resistive loss varies with squared current. Two equal intervals at zero and twice the mean current produce twice the loss calculated at the mean current, for fixed resistance. Averaging the inputs before solving the network can therefore bias energy losses.

Choose a base interval that resolves the decision, the event and the measurement used for acceptance. Keep the controller cadence and settlement period explicit. A device can update every minute, an EMS can decide every five minutes and a tariff can aggregate every quarter-hour. Changing one of those clocks changes a different part of the study.

## Reconstructing an installation

Begin with the physical single-line drawing and the list of revenue meters. Identify whether each profile represents gross demand, local generation or net exchange. A site profile already net of solar production cannot be combined directly with the same solar array a second time.

At a representative timestamp, reconcile the expected meter power by hand. Then inspect the [compiled interface](https://github.com/messlem99/communitysim/wiki/Configuration) for the corresponding names and units. Finally compare the terminal state with the integrated equipment power. These calculations isolate different mistakes. A correct meter total can coexist with a reversed battery efficiency or an incorrect initial state.

---

← [Home](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Software architecture](https://github.com/messlem99/communitysim/wiki/Software-architecture) →
