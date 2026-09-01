# Targets Data & Library

Astruino separates registered target objects from the compact catalog/ephemeris data loaded by `AstroTargetsLibrary`.

## Target Objects

`AstroTarget` is a registered object that selects an `Astro_TargetType` and checks out the corresponding library record as needed.

Current concrete classes are:

* `AstroStaticTarget` - fixed catalog target using stored J2000 coordinates
* `AstroDynamicTarget` - moving target resolved from UTC time

`AstroFactory::addTarget()` chooses the appropriate concrete class.

## Catalog Record

`AstroTargetsLibData` is the actual target-library record. It stores:

* Target type
* Target class
* Catalog/object ID
* Display name
* J2000 right ascension in seconds of time
* J2000 declination in arcseconds
* Moving-target flag

`getCoordinates(unixTime)` returns resolved equatorial coordinates for the requested UTC time.

## Built-In Targets

The built-in data includes:

* All 110 Messier objects
* Useful bright-star targets
* Sun
* Moon
* Mercury
* Venus
* Mars
* Jupiter
* Saturn
* Uranus
* Neptune

## Global Library

The current global instance is:

```Arduino
AstroTargetsLib
```

not the older `AstroLib` / `astroLib` names found in previous documentation.

## Checkout and Return

`AstroTargetsLibrary` uses reference-counted checkout/return behavior:

1. `checkoutTargetsData()` loads/returns the requested record.
2. The library book count increases.
3. Multiple users can share the same loaded record.
4. `returnTargetsData()` decrements the count.
5. A normal built-in record can be released when its count reaches zero.

This avoids keeping the entire catalog expanded in RAM.

## Mount Tracking

A mount can simply call:

```Arduino
mount->setTarget(Astro_TargetType_M42);
```

During tracking, `AstroMount` checks out that catalog entry, resolves its current coordinates, and returns the record again.

## External and User Data

The target library supports SD-card and EEPROM sources and user-supplied target records through `setUserTargetData()` / `dropUserTargetData()`.

This allows custom targets or external catalog storage without changing the mount tracking interface.
