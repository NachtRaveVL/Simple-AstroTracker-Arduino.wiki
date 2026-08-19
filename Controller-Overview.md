# Controller Overview

Astruino provides the common controller services around a DIY astronomical tracking system. It keeps the astronomy calculations, equipment objects, scheduling, measurements, logging, and optional interfaces in one consistent object model.

The architecture is deliberately split into small pieces instead of one large telescope-control routine.

## Core Tracking Flow

A normal tracking path looks like this:

1. The controller obtains the current time and observer location.
2. A target is resolved from `AstroLib` or user-supplied data.
3. The mount converts the target coordinates into the selected mount geometry.
4. The mount applies park state, guide offsets, axis limits, and any position feedback.
5. An axis driver sends the resulting target to the real motion hardware.
6. Position feedback or open-loop state is updated until the mount reaches the requested position.

The exact motor implementation is not part of the coordinate math.

## Controller Responsibilities

The `Astruino` controller owns the system-wide services and default equipment objects used during normal operation.

These include:

* System mode and measurement mode
* Observer location
* Time provider
* Main update processing
* Primary mount
* Cover
* Camera trigger
* Thermal balancer
* Scheduler
* Logger
* Publisher
* Registered object lookup and factory support
* Optional networking and UI support

The controller exposes the scheduler, logger, and publisher in the same general style as Hydruino and Helioduino.

## Equipment Model

The main astronomy-specific objects are:

* `AstroMount`
* `AstroFocuser`
* `AstroCover`
* `AstroCameraTrigger`
* `AstroRail`
* Sensor and actuator objects

A mount can be equatorial, Alt/Az, or single-axis.

A cover is intentionally generic. It can represent a telescope cap, sliding panel, roll-off roof, dome shutter, or another mechanism that can be opened and closed.

## Time and Observer Location

Astronomical coordinates only become a physical pointing direction when the controller knows the time and where the observer is located.

A fixed installation can store its latitude, longitude, and elevation.

The normal `update()` path can use an `AstroTimeProvider`. This keeps the source of UTC separate from the tracking code.

## Configuration and Startup

The normal lifecycle is:

1. Construct the controller.
2. Call `init()`.
3. Configure observer, mount, sensors, actuators, and optional providers.
4. Call `launch()`.
5. Call `update()` from the main loop.

The controller can also be suspended without discarding its configured state.

## Scheduler

`AstroScheduler` coordinates the larger observing sequence.

It handles:

* Nighttime deployment
* Cover opening
* Slewing and tracking
* Alignment settling
* Observation start and stop
* Environmental reporting
* Safe stow
* Fault handling

The scheduler does not need to know how a particular motor or shutter is wired. It works through the mount, cover, observation-device, thermal, and logging interfaces.

## Networking Is Optional

Tracking, target lookup, park behavior, thermal balancing, and local scheduling can all run without networking.

Network features should add remote access or data movement, not become a requirement for basic telescope control.

## UI

The shared tcMenu adapter layer is present so Astruino can follow the same UI architecture as the related controller libraries.

Astruino-specific screens and menus are still TODO work. The source layout is in place without pretending those project-specific menus are finished.

## Host Tests

The repository includes host-side tests for the software-heavy portions of the controller. These are useful for astronomy math, scheduling, object behavior, serialization, and regression checks before hardware testing.

## Source Map

The main source groups are:

* `AstroCoordinates.*` - coordinate and time math
* `AstroEphemeris.*` - moving-target position calculations
* `AstroTargets.*` / `AstroLib.*` - target data and lookup
* `AstroMounts.*` - mount geometry and axis state
* `AstroDrivers.*` - hardware-neutral axis output
* `AstroCover.*` / `AstroCamera.*` - observatory and observation equipment
* `AstroThermal.*` - dew, heater, fan, and optional camera-cooling logic
* `AstroScheduler.*` - observing sequence
* `AstroSensors.*` / `AstroActuators.*` - physical I/O model
* `AstroData.*` / `AstroDatas.*` - serializable configuration
