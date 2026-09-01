# Actuators

Actuators are registered controllable outputs used for heaters, fans, shutter outputs, cover motors, focusers, and other equipment.

## Actuator Base

`AstroActuator` stores the actuator type, enable mode, normalized drive power, activation handles, continuous power usage, and parent rail/mount attachments.

Multiple callers can request the same actuator through activation handles. The actuator resolves those requests according to its configured `Astro_EnableMode`.

## Callback Actuator

`AstroCallbackActuator` sends normalized drive power to application code.

Use it when the real hardware is controlled by another library or an external controller.

## Digital Actuator

`AstroDigitalActuator` drives a binary `AstroDigitalPin`.

Typical uses include shutter relays, heater enables, and other on/off loads.

## Relay Motor Actuator

`AstroRelayMotorActuator` drives a bidirectional motor through separate forward and reverse digital outputs.

Its signed-power convention matches `AstroCover`: positive drive is forward/open and negative drive is reverse/close. The factory helper `addCoverMotorRelay()` creates this actuator type for a cover motor.

The actuator supplies hardware capability; it does not decide when a cover should open or close. That policy stays in `AstroCover` and the scheduler.

## Analog Actuator

`AstroAnalogActuator` drives a normalized variable output through an `AstroAnalogPin`.

Factory helpers use this for variable dew heaters, camera coolers, and fans.

## Focuser

`AstroFocuser` is a position-based actuator using integer device steps.

It supports:

* Absolute movement
* Relative movement
* Minimum/maximum position
* Stop/halt handling
* Optional position feedback
* Application move/stop callbacks

## Factory Helpers

Current convenience builders include:

* `addDewHeaterRelay()`
* `addDewHeaterPWM()`
* `addCoverMotorRelay()`
* `addCameraShutterRelay()`
* `addCameraCoolerPWM()`
* `addFanPWM()`
* `addFocuser()`

These helpers choose the object identity position and register the new main object with the controller.

## Power Rails

Actuators can be linked to software power rails for shared-capacity decisions. See [[Rails]].

Real electrical protection is still required. Do not drive motors, heaters, TECs, roof motors, or similar loads directly from MCU pins.
