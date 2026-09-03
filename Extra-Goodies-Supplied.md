# Extra Goodies Supplied

The repository includes examples, host tests, catalog/string tooling, and optional UI infrastructure in addition to the core controller source.

## Examples

The repository includes:

### `examples/SimpleEquatorial`

A basic two-axis equatorial tracking sketch intended to demonstrate mount-axis hardware setup.

### `examples/AstroLibLookup`

Target-library lookup/coordinate work.

### `examples/NightSession`

A fuller nighttime automation example around mount, cover, camera, environment, logger, and scheduler concepts.

### `examples/ThermalCamera`

Thermal/camera-control example.

### `examples/DataWriter`

External target/string data workflow support.


## Host Tests

The test project can be run with:

```sh
cmake -S tests -B build-host
cmake --build build-host
ctest --test-dir build-host --output-on-failure
```

Host tests are useful for astronomy math, object behavior, scheduling, measurements, serialization, and regression checks.

They cannot prove real motor polarity, gear ratio, backlash, mechanical stiffness, switch wiring, roof travel, cable behavior, or weather response.

## Data and Enum Tools

Development/test sketches support tasks such as:

* Target-library export
* Generated enum string decoding
* Enum conversion checks
* JSON export checks

These exist to keep the embedded string/catalog representation compact and reproducible.

## UI Infrastructure

tcMenu/display/input support is optional and can be omitted from builds that do not need a local UI.

## Optional Communications

Build flags can enable WiFi, AT-command WiFi, Ethernet, GPS, and MQTT.

None is required for the local astronomy/mount/scheduler model.

## Hardware Validation

Use low-risk manual testing before unattended operation. Host software tests do not replace verifying the real mechanism, interlocks, power system, and environmental behavior.
