# Triggers

Triggers convert sensor measurements into condition state used by mounts, rails, and scheduler logic.

Current triggers are sensor-backed `AstroSubObject` instances rather than registered top-level controller objects.

## Trigger Base

`AstroTrigger` owns a sensor attachment and tracks:

* Current `Astro_TriggerState`
* Selected measurement row
* Measurement units/conversion
* De-trigger tolerance
* Optional de-trigger delay

It publishes state changes through its trigger signal.

## Measurement Value Trigger

`AstroMeasurementValueTrigger` compares one measurement against a threshold.

It can trigger below or above that threshold. A separate de-trigger tolerance provides hysteresis when returning to the non-triggered state.

The factory helper is `addThresholdTrigger()`.

## Measurement Range Trigger

`AstroMeasurementRangeTrigger` compares a measurement against low/high limits.

It can trigger outside or inside the configured range and also supports de-trigger tolerance/delay.

The factory helper is `addRangeTrigger()`.

## De-Trigger Delay vs Digital Stable Time

These are separate mechanisms:

* `AstroDigitalSensor::setStateStableTime()` filters a changed binary input before the sensor accepts it.
* A trigger's de-trigger delay controls how long the trigger remains asserted while the measured condition is returning to normal.

This distinction avoids making the trigger responsible for raw switch debouncing.

## Mount Conditions

A mount currently has dedicated trigger attachments for:

* Heating need
* Storming/unsafe-weather condition

The scheduler reads those trigger states when deciding whether to warm, deploy, track, or stow.

A trigger reports the condition. It does not directly drive motors or heaters.
