# Triggers

Triggers turn measurements or application conditions into stable state changes.

Typical astronomy uses include:

* Wind above a safe limit
* Temperature below a heater threshold
* Position outside a desired range
* Rain detected
* Equipment state held long enough to trust

## Trigger Base

`AstroTrigger` stores:

* Current state
* Pending state
* Pending-state start time
* Minimum stable time

A requested change must remain stable for the configured time before the trigger accepts it.

## Threshold Trigger

`AstroThresholdTrigger` compares one numeric value with a threshold.

It can trigger above or below the configured value.

A tolerance adds hysteresis around the threshold so a noisy measurement does not rapidly flip state.

## Range Trigger

`AstroRangeTrigger` uses a low and high boundary.

It can trigger when the value is inside or outside the configured range.

## Stable Time

Weather sensors and mechanical contacts can change briefly without representing a useful state change.

Stable time provides a simple filter:

1. A new state is observed.
2. The trigger records when it began.
3. The state is only accepted if it remains present long enough.

This is useful for switch bounce, wind gusts, and noisy environmental inputs.

## Triggers Versus Scheduler Policy

A trigger answers a condition question.

The scheduler decides what the system should do about that condition.

For example, a wind trigger may report unsafe weather. The scheduler can then stop observing and begin a safe stow.
