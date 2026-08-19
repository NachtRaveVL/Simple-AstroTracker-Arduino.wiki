# Targets Data & Library

Astruino includes `AstroLib` so common targets can be addressed by ID without keeping the complete catalog expanded in RAM.

## Target Data

`AstroTargetData` stores:

* Target ID
* Target class
* Short ID
* Display name
* J2000 right ascension
* J2000 declination
* Visual magnitude
* Moving-target flag
* Modified flag

Fixed targets store compact J2000 coordinates.

Moving targets resolve their coordinates for the requested time.

## Built-In Targets

The current built-in catalog includes:

* All 110 Messier objects
* A useful set of bright stars
* Sun
* Moon
* Mercury
* Venus
* Mars
* Jupiter
* Saturn
* Uranus
* Neptune

The goal is a practical built-in list for tracker testing and normal hobby use, not a replacement for a full astronomical catalog.

## Checkout and Return

`AstroTargetsLibrary` uses a checkout model.

When target data is requested:

1. The library loads or creates the target record.
2. The checkout count is incremented.
3. Repeated users of the same target can share the loaded record.
4. Returning the final normal checkout allows it to be released.

This follows the same memory-saving idea used by the crop library in Hydruino.

## User Targets

User-supplied target records can be installed and later removed.

This is useful for:

* A favorite object not in the built-in set
* A temporary comet or transient target
* A local calibration point
* Testing custom coordinate data

## External Target Data

The library can be configured for SD-card or EEPROM target data.

An external target-loader callback is also available when the application has another storage system.

## Coordinates and Epoch

Fixed catalog positions are stored as J2000 coordinates.

Astruino applies the appropriate coordinate work when resolving a target for the current observation time.

The target library is responsible for the catalog entry. The mount is responsible for turning the resolved sky position into physical axis targets.
