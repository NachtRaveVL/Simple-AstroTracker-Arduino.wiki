# Astruino Wiki

Astruino is a configurable automation controller for DIY astronomical tracking systems built around Arduino-compatible microcontrollers. The current version is **Simple-AstroTracker-Arduino v0.7.0.0**.

The project is intended for garage-built trackers, converted telescope mounts, small observatories, and other hobby astronomy equipment. The controller can run locally with a reliable clock and known observer location. GPS, WiFi, Ethernet, MQTT, and remote interfaces are optional additions.

A useful way to think about the system is:

**Target + Time + Observer Location → Mount Geometry → Axis Drivers → Physical Motion**

At the same time:

**Sensors → Measurements → Triggers / Thermal Logic → Actuators**

The scheduler sits above those paths and coordinates deployment, tracking, observing, and safe stow.

## Main Pages

* [[Controller Overview]] - System architecture, controller lifecycle, offline operation, and source layout
* [[Objects & Data]] - Object identity, attachments, serialized data, revisions, and calibration
* [[Actuators]] - Binary and variable outputs, activation handling, focusers, and equipment control
* [[Sensors]] - Value, callback, digital, and analog measurements
* [[Mounts & Equipment]] - Mounts, covers, focusers, observation devices, limits, and park behavior
* [[Rails]] - Shared electrical capacity tracking
* [[Triggers]] - Threshold and range conditions with stable-time filtering
* [[Drivers & Scheduling]] - Axis drivers plus deploy, track, observe, and safe-stow sequencing
* [[Measurements & Publishing]] - Measurement records, units, polling frames, logging, and publishing
* [[Targets Data & Library]] - Built-in targets, moving targets, checkout/return behavior, and external data
* [[Extra Goodies Supplied]] - Examples, validation tools, optional UI, and support files

## A Useful Mental Model

Astruino keeps the astronomy, mechanism, and hardware interface separated.

A target identifies what should be observed. The mount converts that target into axis positions for the selected mount geometry. Axis drivers send those positions to the actual motion hardware. Position feedback can be supplied when the build has encoders or another measured axis source.

The same idea applies to observatory equipment. A cover knows whether it should open or close. A focuser knows its target position. The scheduler knows when those actions belong in the observing sequence.

This keeps a custom motor driver or garage-built roof mechanism from leaking into the astronomy calculations.

## Offline First

Normal tracking does not require a network connection.

Time can come from the platform clock, RTC, GPS, radio, or another local provider. A fixed installation can use a stored observer location. Optional network services can add remote control, data publishing, or time/location sources without becoming part of the core tracking loop.

## Mechanical Safety

Astruino can enforce software limits, park positions, cover timeouts, and safe-stow sequencing.

Those features do not replace mechanical stops, limit switches, correctly sized motor drivers, fuses, weather protection, or an installation-specific emergency stop. A telescope mount or roof can still damage itself if the physical system is able to move beyond its safe range.
