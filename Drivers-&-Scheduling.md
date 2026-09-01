# Drivers & Scheduling

Drivers and the scheduler solve different parts of the tracking problem.

**An axis driver tells physical hardware where one mount axis should move.**

**The scheduler decides what each registered mount should be doing through the observing cycle.**

# Axis Drivers

`AstroAxisDriver` is the hardware-neutral base used by a mount axis. It provides target-position, stop, update, target-query, and optional position-feedback operations.

## Callback Axis Driver

`AstroCallbackAxisDriver` forwards target and stop requests to application callbacks. An optional callback can return measured axis position.

Use this when a motor driver, motion planner, encoder controller, or external telescope controller already has its own library.

## Servo Axis Driver

`AstroServoAxisDriver` maps an angular target over a configured degree range onto a normalized analog output.

It is useful for simple position-commanded servo hardware.

## STEP/DIR Axis Driver

`AstroStepDirAxisDriver` directly drives common STEP/DIR hardware from the controller update loop.

It provides:

* STEP output
* Direction output
* Optional enable output
* Steps-per-degree conversion
* Configurable maximum steps per second
* Internal step position/target tracking
* Position feedback through the driver's tracked step count

This is a straightforward embedded STEP/DIR path, not a replacement for a high-end acceleration planner. Hardware that needs tightly timed high-rate stepping can be adapted through `AstroCallbackAxisDriver` instead.

# Scheduler

`AstroScheduler` creates one `AstroTracking` process for each registered mount.

The current internal tracking stages are:

`Init`, `Warm`, `Deploy`, `Acquire`, `Track`, `Stow`

These are the states actually used by the current scheduler implementation. A separate legacy `Astro_SchedulerStage` enum still exists in the public defines, but it is not the state machine currently driving `AstroTracking`.

## Init

The process decides where it belongs based on storm state, nighttime state, and whether pre-dusk heating is due.

## Warm

The camera remains stopped, the mount is parked, thermal mode remains day-storage oriented, and the cover remains/returns closed. This stage is used for configured pre-dusk heating before nighttime deployment.

## Deploy

The camera remains stopped, the mount stays parked, thermal mode changes to nighttime observing, and the cover is commanded open.

Once there is no configured cover or the cover reports aligned/not moving without fault, the process can advance.

## Acquire

The cover remains open, the mount is unparked, and tracking is enabled. The stage continues until the mount reports aligned with its current target.

## Track

Night-observing thermal behavior continues and the mount remains tracking. When the camera controller reports ready, observation can start.

## Stow

Observation stops and the mount is commanded to park.

The cover is only commanded closed after:

* The mount reports parked, and
* `cameraSafeToStow()` is true.

A storming trigger forces the scheduler toward this stage. Once fully stowed and conditions/timing permit, the process can later return to warm or deploy.

## Twilight and Reporting

The scheduler calculates daily and next-day sunrise/sunset from system location when location is available. It can also log periodic temperature and wind-speed reports from mount attachments.

`setPreDuskHeatingMins()` controls the configured warmup interval. `setReportInterval()` controls environmental report cadence.

## Safety Boundary

The scheduler coordinates safe order of operations, but it is still software. Covers/roofs that can collide with the telescope should have real limit switches and independent interlocks where needed.
