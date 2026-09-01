# Sensors

Sensors are registered objects that provide measured information to mounts, thermal logic, triggers, rails, logging, and publishing.

The base model is hardware-neutral so controller logic can consume a stored value, callback result, GPIO input, ADC input, or a custom sensor adapter.

## Current Sensor Classes

* `AstroValueSensor`
* `AstroCallbackSensor`
* `AstroBinarySensor`
* `AstroAnalogSensor`
* `AstroDigitalSensor`

All derive from `AstroSensor`.

## Sensor Base

`AstroSensor` stores sensor type, measurement units, the latest measurement, calibration linkage, measurement state, and its registered object identity.

Measurements are associated with polling frames so the publisher can determine whether data is current for a collection cycle.

## Value Sensor

`AstroValueSensor` stores a scalar supplied directly by application code.

## Callback Sensor

`AstroCallbackSensor` calls application code to obtain the next scalar value.

This is a convenient bridge for an existing hardware library.

## Binary Sensor

`AstroBinarySensor` reads a switch-style active/inactive state from an `AstroDigitalPin`.

It supports:

* Active-low pin handling through the pin configuration
* Optional ISR notification through `tryRegisterISR()`
* Configurable minimum stable time before accepting a changed state
* A binary state-change signal
* Direct active-state queries through `isActive()`

Factory helpers use binary sensors for limit switches and rain/wet indicators:

* `addLimitSwitch()`
* `addRainIndicator()`

## Analog Sensor

`AstroAnalogSensor` reads a normalized analog input and can apply user calibration/unit conversion.

Factory helpers currently provide light, temperature, and position sensor starting points.

## Digital Sensor

`AstroDigitalSensor` is the intermediate class for digital protocol sensors. Simple switch-style inputs should use `AstroBinarySensor` instead so they receive the binary state, ISR, and minimum-stable-time behavior.

## Calibration

`AstroCalibrationData` applies a linear `y = A*x + B` transformation. A sensor can use controller-stored calibration data to convert raw normalized readings into engineering values.

## Mount Sensor Attachments

A mount currently exposes attachments used by the scheduler/thermal system for items such as ambient temperature and wind speed. Its thermal balancer has additional attachments for humidity, optics temperature, camera sensor temperature, and camera body temperature.

## Position Feedback

Axis position feedback belongs to the axis-driver interface. If `getPositionDegrees()` returns a measured position, `AstroMount` uses it. Otherwise, the mount advances an internal rate-limited estimate.

## Sensor vs Trigger

A sensor answers **what was measured?**

A [[Triggers|trigger]] answers **has a configured condition been reached?**

The scheduler or another controller component decides what action follows.
