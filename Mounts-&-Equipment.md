# Mounts & Equipment

Astruino keeps the mount, cover, focuser, and observation device as separate pieces so each mechanism can be adapted to the hardware actually available.

## Telescope Mount

`AstroMount` supports:

* Equatorial mounts
* Alt/Az mounts
* Single-axis mounts

The mount stores the observer, active target, axis state, park position, guide offsets, limits, and optional driver/feedback connections.

## Axis State

Each `AstroAxisState` contains:

* Current measured or estimated position
* Current target
* Maximum open-loop slew rate
* Minimum and maximum software limits
* Limit-enabled state

The mount can use open-loop position estimates or actual position feedback.

## Park and Unpark

`park()` moves the mount toward the configured park position.

`unpark()` allows tracking to resume.

The scheduler uses park state during safe stow so the cover is not closed while the telescope is still moving toward its safe position.

## Software Limits

Axis limits can reject a target outside the configured range.

They are useful protection, but they are not a substitute for physical stops or limit switches where over-travel can damage the mount.

Alt/Az azimuth motion supports wrapped movement so crossing the 0/360 degree boundary does not force an unnecessary long move.

## Pulse Guiding

`pulseGuide()` applies an angular guide offset to one axis based on direction, duration, and a multiple of sidereal rate.

The correction remains separate from the base target position and can be cleared when required.

## Axis Drivers

Each axis can use an `AstroAxisDriver`.

The mount can also use direct target and position callbacks.

See [[Drivers & Scheduling]] for the driver layer.

## Cover

`AstroCover` represents a generic open/close mechanism.

It supports:

* Open and close commands
* Travel rate
* Travel timeout
* Optional open limit sensor
* Optional closed limit sensor
* Fault state
* Attached actuator

This can represent a telescope cap, roof, panel, shutter, or similar mechanism.

## Focuser

`AstroFocuser` supports absolute and relative movement in integer steps.

Optional feedback can report the real position instead of relying only on the commanded value.

## Observation Device

`AstroObservationDevice` is the small common interface used by the scheduler.

`AstroCameraTrigger` provides a simple ready/start/stop implementation for a shutter, relay, recorder, or application callback.

The interface is intentionally broader than cameras so other observing equipment can fit the same scheduling path.
