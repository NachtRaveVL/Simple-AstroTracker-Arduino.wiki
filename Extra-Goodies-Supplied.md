# Extra Goodies Supplied

The Astruino repository includes examples, source validators, target-data tools, and UI scaffolding in addition to the core source.

## Examples

The current `develop` branch includes:

### `examples/SimpleEquatorial`

A compact two-axis equatorial tracker example using user-supplied axis callbacks.

### `examples/AstroLibLookup`

Shows target checkout, coordinate lookup, and return through `AstroLib`.

### `examples/NightSession`

Shows the mount, cover, camera trigger, environment state, logger, and scheduler working together.

### `examples/ThermalCamera`

Demonstrates the thermal and camera-cooling path.

### `examples/DataWriter`

Supports target-data export workflows.

## Host Tests

Core software tests can run on a development machine:

```sh
cmake -S tests -B build-host
cmake --build build-host
ctest --test-dir build-host --output-on-failure
python3 tests/validate_source.py
```

These are useful for astronomy math, scheduler state changes, mount logic, serialization, enum conversion, and source validation.

## Real Tracker Tests

A host test cannot prove:

* Motor polarity
* Gear ratio
* Backlash
* Axis calibration
* Home or limit-switch wiring
* Roof or shutter travel
* Cable routing
* Structural stiffness
* Weather response

Test the actual mechanism at low risk before unattended operation.

## Target and Enum Tools

The repository includes development sketches for:

* Target library export
* Enum trie generation/export
* Enum conversion checks
* JSON export checks

These support the compact data and string systems used by the library.

## Optional UI

The shared tcMenu adapter files are present.

Astruino-specific menu content is still TODO work. The UI scaffolding exists so it can follow the same layout as the related controller projects when that layer is filled in.

## Optional Networking

WiFi, ESP-AT WiFi, Ethernet, MQTT, and remote interfaces are optional.

Normal tracking should not depend on them.

## `extra`

The `extra` directory can hold selected device documentation and project support material.

Always verify the exact hardware revision against the manufacturer's documentation before wiring it into the tracker.
