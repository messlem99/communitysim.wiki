[CommunitySim](https://github.com/messlem99/communitysim/wiki/Home) / Reference / 37

## Power and energy

**Active power (kW)** measures the rate of energy transfer. Positive power at a CommunitySim meter means import. A photovoltaic generator producing 2 kW contributes −2 kW to its meter. [Metering](https://github.com/messlem99/communitysim/wiki/Settlement)

**Energy (kWh)** accumulates power over time. One kW maintained for 15 minutes transfers 0.25 kWh. A change in battery energy also depends on conversion efficiency. [Battery dispatch](https://github.com/messlem99/communitysim/wiki/Equipment-models#battery-dispatch)

**Reactive power (kvar)** contributes to AC current and voltage drop. **Apparent power (kVA)** limits the active and reactive powers an inverter can deliver together. [Inverter protection](https://github.com/messlem99/communitysim/wiki/Equipment-models#battery-inverter-protection)

**Per unit (pu)** expresses a quantity relative to its base. A voltage of 0.97 pu is 97% of base voltage. Convert branch impedances to the same base before assembling the network. [Feeder reference](https://github.com/messlem99/communitysim/wiki/Feeder-verification)

**Slack bus** denotes the bus with fixed reference voltage. Its exchange balances injections, loads and network losses. [Power balance](https://github.com/messlem99/communitysim/wiki/Feeder-walkthrough#power-balance)

## Timing and control

**Energy management system (EMS)** refers to the supervisory controller. Its readable and writable channels are defined by the installation. [Controller integration](https://github.com/messlem99/communitysim/wiki/Controller-integration)

**Model predictive control (MPC)** selects actions over a forecast horizon. A receding-horizon controller applies the current action and updates the plan at the next decision. Its terminal value affects the incentive to retain stored energy. [Controller design](https://github.com/messlem99/communitysim/wiki/Controller-design)

**Reinforcement learning (RL)** uses interactions with an environment to learn a policy. Reproducing an action requires the observation order, scaling and learned parameters. [Portable policy](https://github.com/messlem99/communitysim/wiki/Controller-design#portable-policy)

**Issue time** tells the controller when a forecast became knowable. **Target time** identifies the instant being predicted. [Forecast revisions](https://github.com/messlem99/communitysim/wiki/Time-and-feedback#forecast-revisions)

**Expiry** limits the lifetime of a delivered command. **Fallback** specifies the input used in the absence of an active command. [Channel timing](https://github.com/messlem99/communitysim/wiki/Configuration#gateway-and-channel-timing)

## Evidence

**Root mean square error (RMSE)** has the unit of the assessed signal. Squaring gives larger residuals more weight. A pooled score weights samples, so a long idle period can dominate an evaluation. [Charging station](https://github.com/messlem99/communitysim/wiki/Charging-station)

**Held-out data** are observations reserved for assessment after model fitting. Changing a rule after seeing those outcomes gives a new analysis of the same observations. A fresh test requires independent data. [Controller verification](https://github.com/messlem99/communitysim/wiki/Controller-verification)

**Inconclusive** means the available evidence cannot establish the required outcome. An absent required trigger provides one example. **Not applicable** can occur when an optional event never arises. [Tests](https://github.com/messlem99/communitysim/wiki/Tests)

**Terminal state** denotes the equipment state at the horizon. Assigning a value to remaining energy changes the economic comparison without changing physical dispatch in a completed trace. [Storage valuation](https://github.com/messlem99/communitysim/wiki/Energy-bill#storage-at-the-horizon)

---

← [Closed loop studies](https://github.com/messlem99/communitysim/wiki/Closed-loop-studies)<br>
[Contents](https://github.com/messlem99/communitysim/wiki/Home)<br>
[Home](https://github.com/messlem99/communitysim/wiki/Home) →
