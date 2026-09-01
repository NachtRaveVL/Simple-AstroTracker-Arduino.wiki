# Astruino Wiki

Astruino is a configurable automation controller for DIY astronomical tracking systems built around Arduino-compatible microcontrollers. The current `develop` version is **Simple-AstroTracker-Arduino v0.7.2.0**.

The project is aimed at garage-built trackers, converted telescope mounts, small observatories, roll-off roofs, and other hobby astronomy equipment. Normal operation can remain entirely local: a reliable clock and known system location are enough for tracking. GPS, WiFi, Ethernet, MQTT, and UI support are optional additions.

A useful mental model is:

**Target + Time + System Location → Mount Geometry → Axis Driver → Physical Motion**

while:

**Sensors → Measurements → Triggers / Thermal Logic → Actuators**

The scheduler coordinates those pieces for each registered mount.

## Main Pages

* [[Controller Overview]] - Controller lifecycle, registered objects, offline operation, and source layout
* [[Objects & Data]] - Identity, attachments, registration, serialization, revisions, and calibration
* [[Actuators]] - Output classes, activation handling, relay motors, and focusers
* [[Sensors]] - Value, callback, digital, and analog measurements
* [[Mounts & Equipment]] - Mounts, covers, cameras, thermal control, park behavior, and limits
* [[Rails]] - Simple and regulated shared power-capacity models
* [[Triggers]] - Measurement threshold/range conditions and de-trigger behavior
* [[Drivers & Scheduling]] - Axis drivers and the current nighttime scheduler stages
* [[Measurements & Publishing]] - Measurement records, polling frames, logger, and publisher
* [[Targets Data & Library]] - Target objects, catalog data, moving targets, and checkout/return behavior
* [[Extra Goodies Supplied]] - Examples, host tests, optional UI, and support tooling

## Registered Objects vs Sub-Objects

The current registered object families are actuators, sensors, targets, mounts, and rails.

A mount owns several astronomy-specific helpers as sub-objects: its cover, camera controller, and thermal balancer. Axis drivers and triggers are also helper/sub-object mechanisms rather than parallel registered object families.

That distinction matters when reading or extending the source: the controller's object registry is the shared ownership/lookup layer, while the mount owns the equipment state that belongs specifically to that mount.

## Offline First

Normal tracking, target lookup, scheduling, local logging, and thermal logic do not require a network connection.

A fixed installation can use stored latitude/longitude/altitude and an RTC. GPS can update system location when enabled. Network support should add remote access or data movement rather than become a requirement for local safety behavior.

## Mechanical Safety

Astruino provides software limits, park sequencing, cover limit inputs/timeouts, trigger-driven stow behavior, and software power-capacity coordination.

Those features do not replace mechanical stops, real interlocks, fuses, correctly sized motor drivers, safe wiring, weather protection, or an installation-specific emergency stop.
