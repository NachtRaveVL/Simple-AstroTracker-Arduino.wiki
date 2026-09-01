# Measurements & Publishing

Astruino keeps sensor values in measurement structures so values retain timestamp, polling-frame, and unit information as they move through the controller.

## Measurement Types

The current measurement model includes:

* `AstroBinaryMeasurement`
* `AstroSingleMeasurement`
* `AstroDoubleMeasurement`
* `AstroTripleMeasurement`

All derive from `AstroMeasurement`.

## Common Metadata

Every measurement contains:

* UTC timestamp
* Polling frame
* Measurement type

Numeric rows also carry `Astro_UnitsType`.

## Measurement Rows

Multi-value measurements expose multiple rows. Helpers such as `getMeasurementValue()`, `getMeasurementUnits()`, `getMeasurementRowCount()`, and `getAsSingleMeasurement()` provide row access.

`AstroSensorAttachment` remembers the selected measurement row and can convert the result into requested units.

## Polling Frames

The controller's data loop advances the polling frame and requests current sensor readings. Frames let Astruino distinguish a fresh reading from a value carried from an earlier collection cycle.

## Logger

`AstroLogger` is the event/logging subsystem.

It supports:

* Info/warning/error filtering through `Astro_LogLevel`
* System/process/status logging helpers
* SD-card text logging
* Optional WiFiStorage logging
* A log signal for application observers

The scheduler uses it for events such as environmental reports and sequence start/end messages.

## Publisher

`AstroPublisher` builds polling-frame data columns from registered sensors.

It supports:

* SD-card CSV output
* Optional WiFiStorage CSV output
* Optional MQTT publishing
* A publish signal for application observers

Publishing is separate from control. Losing an optional destination should not redefine mount geometry or local scheduler logic.

## Sampling vs Historical Output

Control feedback may need to be updated more frequently than historical sensor data needs to be written. Keep the control rate appropriate to the mechanism and the publishing rate appropriate to storage/network requirements.
