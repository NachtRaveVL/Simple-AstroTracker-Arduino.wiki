# Drivers & Scheduling

Drivers and the scheduler sit between astronomy targets and physical equipment.

They solve different problems.

**A driver tells one mount axis where to move.**

**The scheduler decides what the observing system should be doing.**

# Drivers

`AstroAxisDriver` is the hardware-neutral interface used by a mount axis.

It provides:

* Target position command
* Stop command
* Current target query
* Optional position feedback

## Callback Axis Driver

`AstroCallbackAxisDriver` forwards target, stop, and optional position feedback through application callbacks.

This is the normal bridge when the actual motor hardware already has its own library.

## Servo Axis Driver

`AstroServoAxisDriver` maps an axis angle onto a normalized analog output.

It is intended for simple position-commanded servo hardware within a configured angular range.

More complex stepper or motor systems can use the callback driver or another `AstroAxisDriver` implementation.

# Scheduler

`AstroScheduler` coordinates nighttime operation.

The main sequence is:

`DayStowed → Deploying → Cooling → Slewing → Settling → Observing → Warming → Stowing → SafeStowed`

A separate `Fault` state is used when mount or cover motion cannot safely complete.

## Deployment

When the sun is below the configured deployment altitude and conditions are safe, the scheduler can open the cover and prepare the mount.

## Cooling

If camera thermal control is in use, the scheduler can wait for the observing temperature to stabilize before slewing and beginning the session.

## Slew and Settle

The mount is given the requested target.

Once the axes are aligned within the configured tolerance, the scheduler requires them to remain settled for the configured time before observing begins.

## Observing

The observation device is started when the mount is ready.

The scheduler can continue environmental reporting while the session is active.

## Morning Warm and Stow

When morning twilight reaches the configured stow altitude, observing stops and the mount is commanded toward park.

If the camera has been cooled, the warming stage can bring it back toward a safe stow condition before the normal stowing stage closes the cover.

The cover is only commanded closed after the mount reports parked.

## Unsafe Conditions

An unsafe observation state enters the scheduler's `SafeStowed` path.

Observation stops, the mount parks, thermal control moves to the safe-stowed mode, and the cover closes after the mount reaches park.

## Fault Handling

Mount limit faults and cover movement faults stop normal observation progress.

A cover travel timeout can be used when a commanded motion never reaches its limit sensor.

The physical installation should still have independent protection for failure modes that software cannot catch.

## Thermal Control

The scheduler can use `AstroThermalBalancer` alongside the observing sequence.

Dew protection, electronics heat, fan output, and optional camera cooling remain separate from the mount geometry while sharing the same session timing.
