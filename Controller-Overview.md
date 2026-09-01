# Controller Overview

`Astruino` provides the system-wide services around one or more registered astronomical mounts. It combines object registration, configuration storage, scheduling, logging, publishing, calibration storage, and shared pin handling while leaving telescope mechanics behind mount and driver interfaces.

## Controller Responsibilities

The controller owns or exposes:

* System mode and measurement mode
* System latitude, longitude, and altitude
* Controller-level EEPROM, RTC, SD, network, GPS, control-input, and display setup
* Registered object storage and factory helpers
* Calibration storage and shared pin handlers
* `AstroScheduler scheduler`
* `AstroLogger logger`
* `AstroPublisher publisher`
* Main control, data, and miscellaneous run loops

The controller does **not** own one special primary mount. Mounts are registered objects created through `addMount()` or reconstructed from saved data.

## Normal Lifecycle

A typical system does this:

1. Construct `Astruino`.
2. Call `init()` or a storage-backed initialization method.
3. Set the system location.
4. Create/configure mounts, drivers, sensors, actuators, rails, and triggers.
5. Call `launch()`.
6. Call `update()` continuously.

`launch()` enables the controller run loops. `suspend()` disables them without discarding the configured system.

## Main Run Loops

The controller separates work by purpose:

* The control loop updates registered objects and then the scheduler.
* The data loop advances the polling frame and requests sensor measurements.
* The miscellaneous loop handles publisher output, autosave/free-space work, and optional GPS processing.

With TaskManagerIO enabled these are scheduled tasks. Without multitasking, `update()` calls them directly.

## Mount Ownership

Each `AstroMount` owns:

* `AstroCover`
* `AstroCamera`
* `AstroThermalBalancer`
* Primary and secondary axis-driver attachments
* Wind-speed sensor attachment
* Heating trigger attachment
* Storming trigger attachment

This keeps mount-specific state with the mount while the linked actuators and sensors remain registered system objects.

## Time and Location

The controller stores system location through `setSystemLocation()` / `getSystemLocation()`.

Astronomy calculations that need an observer use that location together with UTC time. If an RTC is configured, Astruino can install it as the TimeLib synchronization source during initialization. Optional GPS processing can update the system location.

`AstroObserver` still exists as a coordinate-math structure, but it is not the main controller configuration object.

## Scheduler

The scheduler examines the controller's registered mounts and creates a tracking process for each one. It coordinates twilight, pre-dusk heating, cover state, mount alignment, camera observation, thermal state, storm-triggered stow, and environmental reporting.

See [[Drivers & Scheduling]].

## Persistence

The controller can initialize/save through EEPROM, SD card, JSON streams, binary streams, and optional WiFiStorage.

`AstroSystemData` stores controller-level settings. Registered objects save through their object-data structures. Runtime motion state is kept in the live objects unless explicitly represented in saved data.

## Networking and UI

WiFi, AT-command WiFi, Ethernet, MQTT, and tcMenu are build-time optional features. Basic local tracking does not require them.

The shared tcMenu infrastructure is present, while Astruino-specific menus/screens remain incomplete work.

## Source Map

The current major source groups are:

* `Astruino.*` - controller lifecycle and shared services
* `AstroCoreLogic.*` - astronomy/control math
* `AstroObject.*`, `AstroAttachments.*`, `AstroModules.*` - object model and registration
* `AstroDrivers.*`, `AstroMounts.*` - axis hardware abstraction and mount behavior
* `AstroCamera.*`, `AstroThermal.*` - mount-owned equipment helpers
* `AstroSensors.*`, `AstroActuators.*`, `AstroTriggers.*` - physical I/O and conditions
* `AstroMeasurements.*` - measurement values, units, and frames
* `AstroTargets.*`, `AstroTargetsLibrary.*` - target objects and catalog data
* `AstroRails.*` - power-capacity coordination
* `AstroScheduler.*`, `AstroLogger.*`, `AstroPublisher.*` - orchestration and reporting
* `AstroData.*`, `AstroDatas.*` - serialization and calibration
