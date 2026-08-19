# Rails

Power rails let Astruino track shared electrical capacity for telescope and observatory equipment.

They are an automation-level resource model, not circuit protection.

## Rail Model

`AstroRail` stores:

* Rail type
* Nominal voltage
* Maximum configured power
* Current requested power

A request can be accepted or rejected based on the remaining configured capacity.

## Why Rails Matter

A telescope system may have several loads that are individually valid but not all desirable at the same time.

Examples include:

* Mount motors
* Dew heaters
* Camera cooling
* Cover or roof motors
* Focusers
* Fans
* Auxiliary electronics

A limited battery, DC supply, or field power system may need those loads coordinated.

## Request and Release

Equipment can request a number of watts from the rail.

When the work is finished, that capacity is released.

A rail with no configured maximum can be treated as effectively unlimited by the software.

## Hardware Protection Still Comes First

Software capacity tracking cannot protect against:

* A short circuit
* A failed motor driver
* A welded relay
* Incorrect wire sizing
* Ground faults
* Battery faults
* A controller crash

Use correctly rated hardware protection for the actual installation.
