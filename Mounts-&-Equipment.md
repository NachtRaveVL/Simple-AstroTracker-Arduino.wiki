# Mounts & Equipment

`AstroMount` is the registered astronomy object that turns a selected sky target into axis targets and owns the mount-specific cover, camera, and thermal helpers.

## Mount Geometries

Current mount types are:

* `Astro_MountType_Equatorial`
* `Astro_MountType_AltAzimuth`
* `Astro_MountType_SingleAxis`

## Axis State

Each `AstroAxisState` stores:

* Current measured or estimated position
* Current target position
* Maximum rate used by the open-loop estimate
* Optional minimum/maximum software limits
* Whether those limits are enabled

A mount can have primary and secondary `AstroAxisDriver` attachments. A single-axis mount only uses the primary axis.

## Target Resolution

`setTarget(Astro_TargetType)` selects the active astronomical target.

For equatorial tracking, the mount uses local sidereal time and the target's resolved equatorial coordinates. Alt/Az mounts convert the target into local azimuth/altitude using system location and time. Single-axis mounts advance at sidereal rate.

## Park and Unpark

`setParkPosition()` defines the physical park target.

`park()` stops tracking and commands the park coordinates. `unpark()` clears the parked state. `track()` only enables tracking when the mount is unparked, not parking, and has not hit a software limit.

## Software Limits

`setAxisLimits()` and `clearAxisLimits()` control per-axis limits.

If a commanded target exceeds an enabled limit, the target is clamped to the boundary, `_limitHit` is set, and tracking stops.

Software limits are not a substitute for physical limits/interlocks where over-travel can cause damage.

## Pulse Guiding

`pulseGuide()` applies a temporary guide offset based on direction, duration, and a multiple of sidereal rate. `clearGuideOffset()` removes pending guide correction.

## Cover

Every mount owns an `AstroCover`.

It supports:

* Open / close / stop
* Normalized position estimate
* Configurable travel rate
* Configurable travel timeout
* Optional open-limit sensor
* Optional closed-limit sensor
* Attached actuator
* Fault state and `clearFault()`

`AstroRelayMotorActuator` is the common two-output forward/reverse cover motor path, but another compatible actuator can be attached.

## Camera

Every mount owns an `AstroCamera` timing controller.

It supports:

* Interval mode
* Exposure mode
* Observation start/stop
* Shutter pulse interval/exposure duration
* Attached camera-shutter actuator

This replaces the older documentation's separate `AstroObservationDevice` / `AstroCameraTrigger` model.

## Thermal Balancer

Every mount owns an `AstroThermalBalancer` for dew protection, electronics heating, camera cooling, and fan control.

See the main README for current sensor/output attachments and thermal modes.

## Focuser

`AstroFocuser` remains a registered actuator object rather than a mount-owned sub-object. Application code can associate/use it with whichever optical train is appropriate.

## Safe Closure

The scheduler does not close a configured cover merely because daylight or a storm was detected. It first drives the mount toward park and checks that the camera thermal state is safe to stow.
