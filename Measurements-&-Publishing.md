# Measurements & Publishing

Astruino uses measurement objects so sensor data keeps its engineering meaning as it moves through the controller.

## Measurement Model

The measurement system supports:

* Binary measurements
* Single-value measurements
* Double-value measurements
* Triple-value measurements

Common metadata includes:

* Timestamp
* Polling frame
* Value or values
* Units for numeric rows

## Measurement Rows

Multi-value sensors can expose several related values in one measurement.

Attachments select the row they need. This keeps a trigger or publisher from accidentally consuming the wrong value from a multi-row device.

## Units

`AstroSingleMeasurement` can convert compatible values between supported units.

Angle and other wrapped values also have helpers for normalizing around a range.

For mount feedback, units and scaling need to match the axis model. Smooth bad data is still bad pointing data.

## Polling Frames

Polling frames give the controller a way to tell whether several values belong to the same collection cycle.

The publisher uses those frames to decide when a complete row of configured sensor data is ready.

## Logger

`AstroLogger` records system events.

Useful events include:

* Deployment and stow
* Cover movement or fault
* Mount limit faults
* Observation start and stop
* Unsafe-condition changes
* Thermal state changes

The logger can write through an optional sink. It does not require networking.

## Publisher

`AstroPublisher` collects selected sensor values into polling-frame columns.

When the configured columns for a frame are ready, the publisher sends the completed row to its configured sink.

File, MQTT, database, or application-specific backends can be layered on top without changing the measurement model.

## Networking Is Not Required

The publisher can be used with a local sink.

MQTT or another network route is only needed when the data actually needs to leave the controller over a network.

Tracking should continue normally if the publishing destination is unavailable.

## Sampling Versus Publishing

A position sensor may need frequent updates for control while historical data only needs to be written every few seconds or minutes.

Use the control rate required by the hardware and a reporting rate appropriate to the data being collected.
