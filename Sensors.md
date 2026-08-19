# Sensors

Sensors provide Astruino with measured information from the telescope, environment, and supporting equipment.

The base model is hardware-neutral so the same controller logic can consume a stored value, callback, GPIO input, ADC input, or a custom adapter.

## Sensor Classes

The current source provides:

* `AstroValueSensor`
* `AstroCallbackSensor`
* `AstroDigitalSensor`
* `AstroAnalogSensor`

All derive from `AstroSensor`.

## Sensor Base

`AstroSensor` stores:

* Sensor type
* Measurement units
* Latest measurement
* Object identity

Polling updates the measurement timestamp and polling frame.

## Value Sensor

`AstroValueSensor` holds a value supplied by application code.

This is useful for measurements that already come from another library or controller.

## Callback Sensor

`AstroCallbackSensor` obtains the next value through a user callback.

This is a convenient adapter for hardware libraries that do not fit the built-in pin classes.

## Digital Sensor

`AstroDigitalSensor` reads a binary value from an `AstroDigitalPin`.

Typical uses include:

* Home switches
* Open/closed contacts
* Rain contacts
* Fault inputs
* Other discrete equipment states

## Analog Sensor

`AstroAnalogSensor` reads a normalized value from an `AstroAnalogPin`.

Possible uses include:

* Position potentiometers
* Light sensors
* Current sensing
* Analog weather sensors
* Other conditioned analog signals

The raw electrical range still needs to be safe for the MCU and calibrated for the actual device.

## Position Feedback

A mount axis can obtain feedback directly from its axis driver or from the mount's position callback.

The important part is that the returned value represents the same physical angle the mount model expects.

Software limits are only useful when the position information behind them is trustworthy.

## Environmental Measurements

Temperature and humidity are especially useful for dew control.

Other weather measurements can be adapted into the sensor model and used by the application to set the controller's `safeToObserve` state.

## Sensor Role

A sensor answers "what is happening?"

A [[Triggers|trigger]] answers "has a configured condition been reached?"

A [[Drivers & Scheduling|driver or scheduler]] decides what action follows.
