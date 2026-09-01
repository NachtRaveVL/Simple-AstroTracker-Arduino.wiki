# Rails

Power rails are registered software objects that coordinate shared electrical capacity for linked actuators.

They are automation-level resource models, not circuit protection.

## Rail Base

`AstroRail` stores the rail type/nominal voltage and common capacity state. It also manages linked objects and exposes a capacity-change signal.

Current concrete rail classes are `AstroSimpleRail` and `AstroRegulatedRail`.

## Simple Rail

`AstroSimpleRail` limits how many linked actuators can be active at once.

This is useful when the loads on a rail are similar enough that a simple active-device count is a practical approximation.

Create one with:

```Arduino
auto rail = astroController.addSimplePowerRail(Astro_RailType_DC12V, 2);
```

## Regulated Rail

`AstroRegulatedRail` models a maximum-power budget.

It can use:

* Configured maximum power
* Attached power-usage sensor
* Attached limit trigger
* Linked actuator continuous-power data

The rail uses those values when deciding whether another actuator can activate.

Create one with `addRegulatedPowerRail()`.

## Why Rails Matter

A field telescope may have mount motors, dew heaters, camera cooling, fans, a focuser, and a cover mechanism sharing the same source. Rail objects let software coordinate those requests before every load is enabled at once.

## Hardware Protection Still Comes First

Software rails cannot protect against shorts, failed drivers, welded relays, incorrect wire sizing, ground faults, battery faults, or controller crashes.

Use properly rated fuses, wiring, connectors, current limits, and power supplies.
