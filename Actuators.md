# Actuators

Actuators are the controllable outputs Astruino uses for motors, relays, heaters, fans, focusers, and other equipment.

## Actuator Base

`AstroActuator` stores:

* Actuator type
* Enablement mode
* Current normalized power
* Activation handles
* Object identity

Several parts of the controller can request the same actuator through activation handles. The actuator resolves those requests according to its enable mode.

## Callback Actuator

`AstroCallbackActuator` sends normalized power to an application callback.

This is useful when the real hardware is controlled by another motor, relay, or device library.

## Digital Actuator

`AstroDigitalActuator` maps actuator state onto an `AstroDigitalPin`.

Typical uses include simple relays, heater enables, fans, and other binary loads.

## Analog Actuator

`AstroAnalogActuator` drives a normalized variable output through an `AstroAnalogPin`.

This can be used for PWM-like heater, fan, lighting, or controller inputs when the connected hardware supports a variable command.

## Telescope Focuser

`AstroFocuser` is a position-based actuator for common stepper focusers and external focus controllers.

It supports:

* Absolute moves
* Relative moves
* Minimum and maximum position
* Stop callback
* Optional position feedback

Positions use integer device steps.

## Activation Handling

Activation handles are useful when several processes want the same physical output.

For example, thermal logic and another equipment-protection routine may both want a heater active. The actuator combines the active requests instead of making each caller own the output pin directly.

## Power Rails

Electrical capacity can be tracked with [[Rails]].

A rail is a software resource model. Real fuses, current limiting, wiring protection, and correctly sized power hardware are still required.

## Hardware Safety

Do not drive motors, heaters, shutters, roofs, or other meaningful loads directly from MCU pins.

Use motor drivers, relay interfaces, fusing, grounding, isolation, and emergency controls appropriate to the actual equipment.
