# Objects & Data

Astruino represents the tracking system as identifiable objects connected through lightweight attachments and interfaces.

The main object families include:

* Actuators
* Sensors
* Mounts
* Rails
* Covers
* Observation devices

Smaller helper objects can sit underneath those registered objects without needing their own top-level identity.

## Object Identity

`AstroIdentity` stores the broad object family, the object type within that family, a position index, a readable key string, and a hashed key.

This gives the controller a stable way to refer to an object without depending on a temporary C++ pointer.

## Objects and Sub-Objects

`AstroObject` is the base for registered system objects.

It provides:

* Identity access
* Update handling
* Linkage tracking
* Revision tracking
* Save-data allocation
* Low-memory handling

`AstroSubObject` is a lightweight child that borrows identity and revision behavior from its parent.

## Attachments

Attachments connect independently created objects without making the higher-level class depend on one hardware implementation.

The current attachment set includes:

* Actuator attachments
* Sensor attachments
* Axis-driver attachments
* Mount attachments
* Rail attachments
* Trigger attachments
* Observation-device attachments

Sensor attachments also keep the selected measurement row and optional conversion parameter.

## Linkages

Registered objects can track who is linked to them.

This is useful when an object is removed or replaced because dependent objects can be told to drop stale references instead of continuing to use an invalid pointer.

## Revision Tracking

`AstroObject` stores a revision value and uses the sign of that value to indicate modified state.

Persistent changes can therefore be distinguished from temporary runtime state.

## System and Object Data

`AstroSystemData` contains controller-level settings such as:

* System name
* System mode
* Measurement mode
* Time-zone offset
* Polling interval
* Observer location
* Scheduler settings
* Logger settings
* Publisher settings

`AstroObjectData` stores the common identity and revision fields needed to reconstruct an object.

`AstroCalibrationData` stores the linear calibration used by compatible measurements and outputs.

## JSON Storage

System, object, target, measurement, scheduler, logger, publisher, and calibration records provide JSON serialization where the current implementation needs it.

The data layer stays separate from the live object so a saved record is not tied to the memory address of a running object.

## Calibration

`AstroCalibrationData` uses the familiar linear form:

`y = A*x + B`

It can be built from two points, a range, a scale, or a servo-style range.

Calibration belongs close to the physical device. Coordinate and scheduling logic should work with meaningful values rather than compensate for an incorrectly scaled sensor or output later.

## Practical Rule

Persistent configuration belongs in the serialized data.

Temporary movement state, current sensor readings, active guide offsets, and other live control results belong in runtime objects unless there is a clear reason to restore them after a restart.
