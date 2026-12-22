[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Equipment and networks / 09

A flexible load has an electrical input and a service obligation. For heating the service concerns temperature over time. For a vehicle it usually concerns energy at disconnection. Equal electricity use across a day can correspond to very different service outcomes.

## Thermal storage

The single-zone model associates a heat capacity with the room and a thermal conductance with the path to outside air. The electrical analogy represents temperature as voltage and heat flow as current. A larger heat capacity slows a temperature change for the same net heat input, as Figure 1 illustrates.

<picture>
  <source media="(max-width: 550px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/thermal.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/thermal-wide.svg" width="100%" alt="An outdoor temperature source connects through thermal resistance to a room node with heat capacity and a heat input.">
</picture>

**Figure 1.** Thermal resistance 1/G in K/kW and heat capacity C in kWh/K. The source combines heating and other gains.

Suppose the outdoor temperature is 8 °C and the room is at 20 °C. With conductance of 0.6 kW/K the loss is 7.2 kW. A heat pump drawing 3 kW at a coefficient of performance of 3 supplies 9 kW of heat. The initial surplus of 1.8 kW raises the temperature at 0.36 K per hour for a 5 kWh/K room.

That initial rate changes as the room warms. Every additional degree increases the loss by 0.6 kW. With the heat pump continuously on and no other gains, the limiting temperature is 8 + 9/0.6, or 23 °C. If the outdoor temperature fell to 3 °C, the limiting temperature would be 18 °C. Under those conditions, even continuous permission could not sustain a 19 °C comfort floor.

This steady-state check separates an undersized heat source from a scheduling error. To establish how long the room can remain comfortable during a curtailment, the initial temperature and thermal capacity must also enter the calculation.

## Sampling and hysteresis

The thermostat checks its thresholds at multiples of the configured sampling period. At a 20 °C setpoint with a 1 K deadband it demands heat at or below 19.5 °C and clears demand at or above 20.5 °C. Inside the band it retains its previous demand.

A supervisory permit enables the heat pump only when the thermostat calls for heat and the equipment is available. If a permit returns while demand remains false, the electrical power can stay at zero. If demand persisted through the interruption, heating can resume immediately at an enabled interval.

The thermostat sees the opening temperature. On a 15-minute grid, the room can cross a threshold during the interval and respond only at the next sample. Increasing the number of steps between thermostat checks extends that delay. The [curtailment example](https://github.com/messlem99/communitysim/wiki/Comfort-and-recovery) relates the interval label to the temperature at its end.

## Vehicle sessions

An electric vehicle introduces an arrival state and a departure event. At the first connected interval the charger needs the arriving energy. During the session the accepted charging power cannot exceed the request, charger rating, station allocation or the power needed to fill the remaining capacity.

When the connection changes from present to absent, the model copies the previous energy into the departure record. The current connected-energy output then returns to zero. A calculation based only on the latter would report an empty battery at every departure.

For an arrival at 1 kWh and one 15-minute opportunity at 2 kW with unit efficiency, departure energy is 1.5 kWh. Moving the 2 kW request to the first disconnected interval delivers no energy. Moving it to a stationary battery preserves the site's aggregate charging power while leaving the vehicle at 1 kWh.

A departure requirement should identify the event, the required energy and the case in which no departure occurs. A simulation ending before the disconnect can provide a final connected state. It cannot provide an observed departure from that session.

## Shared charging stations

For a station limited to 172.5 kW, equal shares are 86.25 kW. One vehicle requesting 40 kW releases 46.25 kW to the other. The second vehicle can draw 132.5 kW if it requests at least that much. When both request less than their shares, the unused power remains available.

The allocator can also represent startup time. Suppose both vehicles request 150 kW, the first is ready throughout a 60-second step and the second becomes ready after 20 seconds. During the first 20 seconds the first vehicle receives 150 kW. During the remaining 40 seconds each receives 86.25 kW. The interval averages are 107.5 kW and 57.5 kW. Their sum of 165 kW is below the station rating because the first vehicle could use only 150 kW while alone.

The allocator supplies limits to the chargers. A nearly full vehicle can accept less energy than its allocation permits. The [charging station study](https://github.com/messlem99/communitysim/wiki/Charging-station) compares the modeled response with measured AC power and separates active sessions from idle periods.

---

← [Distribution networks](https://github.com/messlem99/communitysim/wiki/Distribution-networks)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Equipment models](https://github.com/messlem99/communitysim/wiki/Equipment-models) →
