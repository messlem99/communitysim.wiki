# CommunitySim

## Introduction

CommunitySim simulates the operation of electrical installations under supervisory control. It calculates how decisions about batteries, electric vehicle charging and heating affect equipment state, electrical demand and the cost of energy. A simulation can cover a single metering point or several participants connected to a distribution feeder.

A supervisory controller decides when to use equipment and how much power to request. Local controls determine what the equipment can deliver. A battery inverter can reach its apparent-power limit, a vehicle can disconnect, and a thermostat can stop a heat pump even when the controller permits heating. CommunitySim records each decision alongside the conditions that governed its outcome.

Consider a home with a battery and a solar installation. Their meters determine which power flows appear on each bill, as Figure 1 illustrates. The single-line drawing represents the AC connections for the [site experiment](https://github.com/messlem99/communitysim/wiki/First-simulation). The inverter symbols identify the physical conversion boundaries. The site model represents each device through its AC power and omits the switching circuitry.

<picture>
  <source media="(max-width: 490px)" srcset="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/installation.svg">
  <img src="https://raw.githubusercontent.com/wiki/messlem99/communitysim/figures/installation-wide.svg" width="100%" alt="The utility supplies two metering points. The home supplies a load and a battery converter. A separate meter connects the PV inverter.">
</picture>

**Figure 1.** Two-meter installation. Blue converter symbols mark the AC and DC interfaces. Green denotes the battery and photovoltaic array.

At noon the load may draw 3 kW while the array supplies 2 kW. With an idle battery the home imports 3 kW and the producer exports 2 kW. A lossless upstream measurement would register only 1 kW of net import. That single number cannot identify either participant's exchange.

Now let the battery discharge at 2 kW. The home's import falls to 1 kW. The producer still exports 2 kW. The combined exchange reverses direction, yet the resident still buys electricity. A financial assessment needs the individual meters. A voltage assessment also needs the locations of the devices and the impedances between them.

## The simulation model

An **installation** defines which equipment exists, how it connects and which signals the controller can read or write. An **experiment** gives that installation a clock, initial conditions, operating profiles and acceptance criteria. The **controller** selects actions using the information available at each decision.

These distinctions allow two kinds of study. Holding the installation and experiment fixed isolates the effect of replacing a controller. Holding the controller fixed and changing a condition, such as a vehicle departure time, tests sensitivity to that condition. Each study needs a different comparison.

The engine advances through discrete intervals. At each decision it forms an observation from available measurements and issued forecasts. Commands travel through the configured communication paths. Equipment responds to the active setpoints and local conditions. The engine then calculates meter quantities and, where configured, a balanced radial power flow. Stored energy and temperature carry the consequences into the next interval.

## Reading the results

A successful run produces a time history. The history supports several distinct conclusions, as Table 1 illustrates.

**Table 1.** Evidence for interpreting a dispatch decision.

| Engineering question | Evidence |
| --- | --- |
| Information available at issue | Measurement quality, sample time and forecast issue time |
| Delivery of the request | Channel events, arrival time and active setpoint |
| Physical response | Equipment output, state change and applicable limits |
| Effect on participants | Directional meter registers, tariffs and allocation rules |
| Effect on the network | Bus voltage, branch current, losses and slack exchange |

The time resolution limits each conclusion. A compliant quarter-hour average cannot establish that a short current peak stayed within a protective device's rating. A balanced feeder solution cannot resolve unequal phase loading. The [validation studies](https://github.com/messlem99/communitysim/wiki/Validation) identify the reference measurements and operating conditions available for each model.

## Reading paths

* **Understand the model**: [Physical boundaries](https://github.com/messlem99/communitysim/wiki/System-boundaries) → [Software architecture](https://github.com/messlem99/communitysim/wiki/Software-architecture) → [Simulation engine](https://github.com/messlem99/communitysim/wiki/Simulation-engine) → [Time and feedback](https://github.com/messlem99/communitysim/wiki/Time-and-feedback)
* **Build a model**: [First simulation](https://github.com/messlem99/communitysim/wiki/First-simulation) → [Workspace](https://github.com/messlem99/communitysim/wiki/Workspace) → [Configuration](https://github.com/messlem99/communitysim/wiki/Configuration)
* **Study electrical behavior**: [Battery operation](https://github.com/messlem99/communitysim/wiki/Battery-operation) → [Inverter capability](https://github.com/messlem99/communitysim/wiki/Inverter-capability) → [Distribution networks](https://github.com/messlem99/communitysim/wiki/Distribution-networks)
* **Evaluate flexibility**: [Heating and vehicle charging](https://github.com/messlem99/communitysim/wiki/Flexible-demand) → [Predictive control](https://github.com/messlem99/communitysim/wiki/Predictive-control) → [Settlement](https://github.com/messlem99/communitysim/wiki/Settlement)
* **Assess a controller**: [Communication timing](https://github.com/messlem99/communitysim/wiki/Communication-timing) → [Experiment design](https://github.com/messlem99/communitysim/wiki/Experiment-design) → [Controller verification](https://github.com/messlem99/communitysim/wiki/Controller-verification)
* **Reproduce results**: [Python API](https://github.com/messlem99/communitysim/wiki/Python-API) → [Commands and reports](https://github.com/messlem99/communitysim/wiki/Commands-and-reports) → [Field cases](https://github.com/messlem99/communitysim/wiki/Field-cases)

## Contents

### Foundations

* [System boundaries](https://github.com/messlem99/communitysim/wiki/System-boundaries)
* [Software architecture](https://github.com/messlem99/communitysim/wiki/Software-architecture)
* [Simulation engine](https://github.com/messlem99/communitysim/wiki/Simulation-engine)
* [Time and feedback](https://github.com/messlem99/communitysim/wiki/Time-and-feedback)
* [Communication timing](https://github.com/messlem99/communitysim/wiki/Communication-timing)

### Equipment and networks

* [Battery operation](https://github.com/messlem99/communitysim/wiki/Battery-operation)
* [Inverter capability](https://github.com/messlem99/communitysim/wiki/Inverter-capability)
* [Distribution networks](https://github.com/messlem99/communitysim/wiki/Distribution-networks)
* [Flexible demand](https://github.com/messlem99/communitysim/wiki/Flexible-demand)
* [Equipment models](https://github.com/messlem99/communitysim/wiki/Equipment-models)
* [Feeder walkthrough](https://github.com/messlem99/communitysim/wiki/Feeder-walkthrough)
* [Comfort and recovery](https://github.com/messlem99/communitysim/wiki/Comfort-and-recovery)

### Supervisory control

* [Controller design](https://github.com/messlem99/communitysim/wiki/Controller-design)
* [Predictive control](https://github.com/messlem99/communitysim/wiki/Predictive-control)
* [Controller integration](https://github.com/messlem99/communitysim/wiki/Controller-integration)
* [Controller comparison](https://github.com/messlem99/communitysim/wiki/Controller-comparison)

### Energy and economics

* [Settlement](https://github.com/messlem99/communitysim/wiki/Settlement)
* [Energy bill](https://github.com/messlem99/communitysim/wiki/Energy-bill)
* [Experiment design](https://github.com/messlem99/communitysim/wiki/Experiment-design)

### Working with CommunitySim

* [First simulation](https://github.com/messlem99/communitysim/wiki/First-simulation)
* [Workspace](https://github.com/messlem99/communitysim/wiki/Workspace)
* [Configuration](https://github.com/messlem99/communitysim/wiki/Configuration)
* [Examples](https://github.com/messlem99/communitysim/wiki/Examples)
* [Project records](https://github.com/messlem99/communitysim/wiki/Project-records)
* [Python API](https://github.com/messlem99/communitysim/wiki/Python-API)
* [Commands and reports](https://github.com/messlem99/communitysim/wiki/Commands-and-reports)
* [Diagnostics](https://github.com/messlem99/communitysim/wiki/Diagnostics)

### Verification and validation

* [Tests](https://github.com/messlem99/communitysim/wiki/Tests)
* [Evidence qualification](https://github.com/messlem99/communitysim/wiki/Evidence-qualification)
* [Controller verification](https://github.com/messlem99/communitysim/wiki/Controller-verification)
* [Feeder verification](https://github.com/messlem99/communitysim/wiki/Feeder-verification)
* [Validation](https://github.com/messlem99/communitysim/wiki/Validation)

### Field studies

* [Field cases](https://github.com/messlem99/communitysim/wiki/Field-cases)
* [Campus battery](https://github.com/messlem99/communitysim/wiki/Campus-battery)
* [Charging station](https://github.com/messlem99/communitysim/wiki/Charging-station)
* [Closed loop studies](https://github.com/messlem99/communitysim/wiki/Closed-loop-studies)

### Reference

* [Glossary](https://github.com/messlem99/communitysim/wiki/Glossary)

## License and citation

[Source revision](https://github.com/messlem99/communitysim/tree/bfdf9cadf54419a3006c997abd8d433749878a28) / [License](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/LICENSE) / [Citation](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/CITATION.cff) / [Third-party notices](https://github.com/messlem99/communitysim/blob/bfdf9cadf54419a3006c997abd8d433749878a28/THIRD_PARTY_NOTICES.md)

The project license grants qualifying academic research use with attribution to CommunitySim and Messlem Abdelkader. Other uses require a separate paid written license. Consult the license for the applicable conditions.
