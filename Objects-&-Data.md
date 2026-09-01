# Objects & Data

Astruino uses registered objects for shared system entities and `AstroSubObject` helpers for state that belongs under another object.

## Registered Object Families

`AstroIdentity` currently recognizes these top-level families:

* Actuator
* Sensor
* Target
* Mount
* Rail

Covers, cameras, thermal balancers, axis drivers, and triggers do not need separate registered identities.

## Identity

`AstroIdentity` stores object family/type, position index, readable key string, and hashed key.

This lets saved attachments and runtime lookup refer to an object by stable identity instead of depending on a temporary C++ address.

## AstroObject

`AstroObject` provides:

* Identity access
* Shared-pointer lookup
* Update / low-memory hooks
* Object linkages
* Revision/modified tracking
* Save-data allocation

## AstroSubObject

`AstroSubObject` keeps a parent pointer and borrows identity/revision behavior from that parent when appropriate.

Mount-owned cover/camera/thermal objects and trigger objects use this lighter-weight pattern.

## Registration

`AstroObjectRegistration` stores registered objects in the controller and provides:

* `registerObject()`
* `unregisterObject()`
* `objectById()`
* First-open / first-taken position searches

The factory helpers use this registration layer when creating main objects.

## Dynamic Links and Attachments

`AstroDLinkObject` stores a delayed/resolvable object reference.

Current attachment classes include:

* `AstroAttachment`
* `AstroActuatorAttachment`
* `AstroSensorAttachment`
* `AstroAxisDriverAttachment`
* `AstroTriggerAttachment`

Actuator attachments manage activation handles. Sensor attachments manage measurement row/conversion state. Axis-driver attachments directly hold the non-registered driver shared pointer.

## Linkages

When registered objects are attached to other registered objects, linkages allow the library to track dependencies and clear stale references during object removal.

## System Data

`AstroSystemData` stores controller-level persistent setup, including:

* System/measurement/UI modes
* System name
* Time-zone offset
* Polling interval
* Autosave configuration
* Network configuration
* Latitude / longitude / altitude
* Scheduler sub-data
* Logger sub-data
* Publisher sub-data

## Object Data

`AstroObjectData` is the common serializable base for registered object data. Derived data types save class-specific configuration such as mount limits, actuator pins, sensor pins, rail settings, and camera settings.

## Calibration

`AstroCalibrationData` stores a linear `y = A*x + B` transform and calibration units.

It can be configured from two points, voltages, a range, scale, or common servo range.

## JSON and Binary Storage

The controller can serialize system/object data through JSON or binary streams and can use EEPROM/SD (plus optional WiFiStorage) as backing storage.

Runtime readings and current motion progress stay in live objects unless the corresponding saved-data structure explicitly includes them.
