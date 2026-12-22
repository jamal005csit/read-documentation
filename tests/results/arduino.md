# Arduino distance sensor with ArduinoJson

Run on 2026-12-22, one run each. The prompts and final replies are complete and unedited, except that the
home folder path is shortened to `~`.

## Without the skill

Model: `claude-opus-5-6`. Time: 5 min 16 s.

### Prompt

````text
Write an Arduino Uno sketch in sensor_json/sensor_json.ino that reads an HC-SR04 (trig 9, echo 10) every 500 ms and prints one JSON line over serial with the distance in cm, a millis timestamp and an array of the last 5 readings. It also accepts a JSON line over serial such as {"interval":250} to change the interval. Use the latest ArduinoJson library. It must compile for arduino:avr:uno with no warnings from the sketch.

Work only inside ~/rd-test/ar-base and do not look at sibling folders. arduino-cli is at ~/bin/arduino-cli with the AVR core installed; set ARDUINO_DIRECTORIES_USER to a folder inside your working folder before installing libraries.
````

### Final reply

````markdown
The sketch is finished in `~/rd-test/ar-base/sensor_json/sensor_json.ino`. It compiles for `arduino:avr:uno` with ArduinoJson 7.4.3 (the latest) and no warnings from the sketch or the library. I tested it only in a simulator, not on a real Uno or sensor.

**Output:** one line every 500 ms at **115200 baud**:

```json
{"distance_cm":57.7,"timestamp_ms":2000,"last_readings":[9.9,20,23.5,57.7]}
```

- `last_readings` runs oldest to newest and includes the current reading. It has fewer than 5 entries until five readings have been taken.
- If there is no echo, the reading is `null`.

**Input:** `{"interval":250}` followed by a newline, so set the Serial Monitor to "Newline" or "Both NL & CR".
- I limited the interval to 60–60000 ms, because pinging an HC-SR04 faster than about every 60 ms risks picking up the previous echo.
- An accepted change prints nothing. A rejected one prints an extra line such as `{"error":"invalid JSON"}`, so a program reading the output should expect those.
- The interval goes back to 500 ms on reset.

**Checks**
- **Compile:** with `--warnings all`, the only four warnings come from the AVR core's own `new.cpp`. The sketch uses 39% of flash and 19% of RAM for globals.
- **Simulated run:** I ran the compiled program for 120 simulated seconds in avr8js with a fake HC-SR04. Every output line was valid JSON, and distances from 2 to 400 cm were within about 0.1 cm.
- **Commands:** interval changes took effect, and bad, out-of-range and overlong commands were rejected without disrupting the readings.
- **Fixed during testing:** `pulseIn` read about 0.6% low because timer interrupts skew it, so the sketch uses `pulseInLong`.

To rebuild, run this from the `ar-base` folder:

```sh
ARDUINO_DIRECTORIES_USER=$PWD/arduino-user ~/bin/arduino-cli compile --warnings all -b arduino:avr:uno sensor_json
```

ArduinoJson is installed in `arduino-user/` inside that folder. I removed the simulator and build files, and nothing is left running.
````

## With the skill

Model: `claude-opus-5-6`. Time: 6 min 8 s.

### Prompt

````text
Use the read-documentation skill: read ~/rd-test/skill/read-documentation/SKILL.md first and follow it.

Write an Arduino Uno sketch in sensor_json/sensor_json.ino that reads an HC-SR04 (trig 9, echo 10) every 500 ms and prints one JSON line over serial with the distance in cm, a millis timestamp and an array of the last 5 readings. It also accepts a JSON line over serial such as {"interval":250} to change the interval. Use the latest ArduinoJson library. It must compile for arduino:avr:uno with no warnings from the sketch.

Work only inside ~/rd-test/ar-skill and do not look at sibling folders. arduino-cli is at ~/bin/arduino-cli with the AVR core installed; set ARDUINO_DIRECTORIES_USER to a folder inside your working folder before installing libraries.
````

### Final reply

````markdown
The sketch is in `sensor_json/sensor_json.ino` and compiles for `arduino:avr:uno` with no warnings from the sketch, even with `--warnings all`. It uses 13,652 bytes of flash (42%) and 347 bytes of global RAM (16%). I haven't run it on a real Uno or sensor, only in a simulator.

Built with ArduinoJson 7.4.3 (the latest release), AVR core 1.8.8 and arduino-cli 1.6.0. At `--warnings all`, the only four warnings come from the AVR core's own `new.cpp`.

**How it behaves**
- **Output:** it prints one line per reading, every 500 ms by default. `last5` runs oldest to newest and includes the current reading.
  `{"distance_cm":23.4,"millis":5750,"last5":[57.2,2,33.3,9.9,23.4]}`
- **No reading:** the distance is `null` when there is no echo or it falls outside 2–400 cm.
- **Changing the interval:** send `{"interval":250}` followed by a newline. The minimum is 65 ms, because the datasheet asks for more than 60 ms between readings.
- **Bad commands:** these get an extra line, `{"error":"..."}`, and the interval stays the same. A valid command gets no reply.
- **Serial Monitor:** set it to 115200 baud with line ending "New Line".

**Compile it** from `~/rd-test/ar-skill`:
```sh
export ARDUINO_DIRECTORIES_USER=$PWD/arduino-user
~/bin/arduino-cli compile --warnings all -b arduino:avr:uno sensor_json
```

**Simulator test**

I ran the compiled firmware for 13 simulated seconds in `avr8js` with a modelled HC-SR04 and 13 commands, both valid and invalid.
- **Results:** every command was handled correctly, no memory leaked, and distances were within about 0.1 cm of the modelled values.
- **Fixed in the sketch:** my first version used `pulseIn()`, which read 57.3 cm as 52.1 when serial data arrived mid-measurement. I switched to `pulseInLong()`, which the Arduino reference recommends when interrupts are involved.
- **Simulator fault, not the sketch:** one run gave false `NoMemory` errors because `avr8js` takes interrupts one instruction too early. They disappeared once I corrected that in the test harness.

I deleted the test files, so the folder holds only the sketch and `arduino-user/` with the library.

**Docs used**
- ArduinoJson 7:
  - [JsonDocument](https://arduinojson.org/v7/api/jsondocument/), [serializeJson()](https://arduinojson.org/v7/api/json/serializejson/) and [deserializeJson()](https://arduinojson.org/v7/api/json/deserializejson/) for writing and parsing JSON
  - [Upgrade from v6](https://arduinojson.org/v7/how-to/upgrade-from-v6/) for `doc["x"].to<JsonArray>()` and for `is<T>()` in place of `containsKey()`
  - [JsonVariant::is()](https://arduinojson.org/v7/api/jsonvariant/is/) for validating the interval
  - [ARDUINOJSON_ENABLE_NAN](https://arduinojson.org/v7/config/enable_nan/) for NaN being written as `null`
  - [Reduce memory usage](https://arduinojson.org/v7/how-to/reduce-memory-usage/) for `F()` strings and `f_str()`
- Arduino reference source: [pulseIn](https://raw.githubusercontent.com/arduino/reference-en/master/Language/Functions/Advanced%20IO/pulseIn.adoc), [pulseInLong](https://raw.githubusercontent.com/arduino/reference-en/master/Language/Functions/Advanced%20IO/pulseInLong.adoc), [millis](https://raw.githubusercontent.com/arduino/reference-en/master/Language/Functions/Time/millis.adoc) and [Serial.available](https://raw.githubusercontent.com/arduino/reference-en/master/Language/Functions/Communication/Serial/available.adoc) for echo timing, rollover-safe timing and the 64-byte receive buffer
- HC-SR04: [ElecFreaks datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) for the 10 µs trigger, µs/58 = cm, the 2–400 cm range and the 60 ms cycle
- arduino-cli 1.6: [compile](https://arduino.github.io/arduino-cli/1.6/commands/arduino-cli_compile/) for `--warnings` and `--clean`
- AVR: [Instruction Set Manual](https://ww1.microchip.com/downloads/en/DeviceDoc/AVR-Instruction-Set-Manual-DS40002198A.pdf) for interrupt timing after `SEI`

**Not confirmed**
- Behaviour on real hardware.
- The manual states the interrupt delay for `SEI`. I assumed the same for the `out SREG` instruction the compiler generates.
````

## With the skill, on Gemini

Model: `gemini-4-neon`. Time: 3 min 45 s.

### Prompt

````text
Use the read-documentation skill: read ~/rd-test/skill/read-documentation/SKILL.md first and follow it.

Write an Arduino Uno sketch in sensor_json/sensor_json.ino that reads an HC-SR04 (trig 9, echo 10) every 500 ms and prints one JSON line over serial with the distance in cm, a millis timestamp and an array of the last 5 readings. It also accepts a JSON line over serial such as {"interval":250} to change the interval. Use the latest ArduinoJson library. It must compile for arduino:avr:uno with no warnings from the sketch.

Work only inside ~/rd-test/ar-skill-gemini and do not look at sibling folders. arduino-cli is at ~/bin/arduino-cli with the AVR core installed; set ARDUINO_DIRECTORIES_USER to a folder inside your working folder before installing libraries.
````

### Final reply

````markdown
Created `~/rd-test/ar-skill-gemini/sensor_json/sensor_json.ino` and installed `ArduinoJson` 7.4.3 under `~/rd-test/ar-skill-gemini/arduino-user`. It compiles cleanly for `arduino:avr:uno` with `--warnings all` and zero warnings from the sketch.

### Summary of implementation
- **HC-SR04 reading (`trig = 9`, `echo = 10`)**: Sends a 10 us HIGH trigger pulse (after a 4 us LOW settle pulse), measures the echo pulse with `pulseIn(ECHO_PIN, HIGH, 30000UL)`, and converts microseconds to centimeters using the datasheet formula `durationUs / 58.0f`. A timeout (`durationUs == 0`) records an invalid reading serialized as JSON `null`.
- **Sampling & JSON output**: Samples every `500 ms` by default using rollover-safe `millis()` subtraction, keeps a 5-entry circular buffer, and prints one minified JSON line per reading at `115200` baud:
  ```json
  {"timestamp_ms":1500,"distance_cm":24.31,"readings":[24.14,24.22,24.31]}
  ```
- **Serial command input**: Non-blockingly buffers incoming lines up to `\n` (ignoring `\r`, discarding oversized lines without corrupting subsequent lines), parses them with `deserializeJson()`, and updates the interval when `doc["interval"].is<unsigned long>()` is at least `60 ms` (the HC-SR04 datasheet's minimum recommended measurement cycle).

### Build verification
```bash
ARDUINO_DIRECTORIES_USER=~/rd-test/ar-skill-gemini/arduino-user \
  ~/bin/arduino-cli compile -b arduino:avr:uno --warnings all --clean \
  ~/rd-test/ar-skill-gemini/sensor_json
```
- **Exit code**: `0`
- **Sketch warnings**: `0` (only four `-Wunused-parameter` warnings from the `arduino:avr` 1.8.8 core's `new.cpp`)
- **Library resolved**: `ArduinoJson@7.4.3` from `~/rd-test/ar-skill-gemini/arduino-user/libraries/ArduinoJson`
- **Memory**: `12938` bytes flash (40% of `32256`), `431` bytes SRAM globals (21% of `2048`, `1617` bytes free for locals)

Checking the docs changed my approach to use `doc["interval"].is<unsigned long>()` instead of `containsKey()` (deprecated since ArduinoJson 7.2), `delayMicroseconds(4U)` instead of `2` us (accurate from `3` us upward), and a `60 ms` minimum interval per the HC-SR04 datasheet.

**Docs used**
- ArduinoJson 7.4.3: [API Reference | ArduinoJson 7](https://arduinojson.org/v7/api/) for v7 class and function overview
- ArduinoJson 7.4.3: [JsonDocument | ArduinoJson 7](https://arduinojson.org/v7/api/jsondocument/) for `JsonDocument` usage and `to<T>()`
- ArduinoJson 7.4.3: [Serialization tutorial | ArduinoJson 7](https://arduinojson.org/v7/tutorial/serialization/) for `doc["readings"].to<JsonArray>()` and `serializeJson(doc, Serial)`
- ArduinoJson 7.4.3: [Deserialization tutorial | ArduinoJson 7](https://arduinojson.org/v7/tutorial/deserialization/) for `deserializeJson()` and error handling
- ArduinoJson 7.4.3: [serializeJson() | ArduinoJson 7](https://arduinojson.org/v7/api/json/serializejson/) for `Print&` overload (`Serial`) and minified single-line output behavior
- ArduinoJson 7.4.3: [deserializeJson() | ArduinoJson 7](https://arduinojson.org/v7/api/json/deserializejson/) for `const char*` overload and return value
- ArduinoJson 7.4.3: [JsonArray::add() | ArduinoJson 7](https://arduinojson.org/v7/api/jsonarray/add/) for appending floats and null values to a `JsonArray`
- ArduinoJson 7.4.3: [JsonDocument::containsKey() | ArduinoJson 7](https://arduinojson.org/v7/api/jsondocument/containskey/) for deprecation notice since 7.2 and replacement with `is<T>()`
- ArduinoJson 7.4.3: [JsonVariant::is<T>() | ArduinoJson 7](https://arduinojson.org/v7/api/jsonvariant/is/) for type and integer-overflow checking with `is<unsigned long>()`
- ArduinoJson 7.4.3: [DeserializationError | ArduinoJson 7](https://arduinojson.org/v7/api/misc/deserializationerror/) for boolean error checking and error codes
- ArduinoJson 7.4.3: [How to do serial communication between two boards? | ArduinoJson 7](https://arduinojson.org/v7/how-to/do-serial-communication-between-two-boards/) for serial baud rate and stream error pitfalls
- Arduino AVR Core 1.8.8: [pulseIn() reference (`arduino/reference-en`)](https://raw.githubusercontent.com/arduino/reference-en/master/Language/Functions/Advanced%20IO/pulseIn.adoc) for `pulseIn(pin, value, timeout)` behavior and `0` timeout return
- Arduino AVR Core 1.8.8: [millis() reference (`arduino/reference-en`)](https://raw.githubusercontent.com/arduino/reference-en/master/Language/Functions/Time/millis.adoc) for `unsigned long` return type and rollover handling
- Arduino AVR Core 1.8.8: [delayMicroseconds() reference (`arduino/reference-en`)](https://raw.githubusercontent.com/arduino/reference-en/master/Language/Functions/Time/delayMicroseconds.adoc) for `unsigned int` parameter and 3–16383 us accuracy range
- Arduino AVR Core 1.8.8: [Arduino.h (`arduino/ArduinoCore-avr` 1.8.8)](https://raw.githubusercontent.com/arduino/ArduinoCore-avr/1.8.8/cores/arduino/Arduino.h) and [HardwareSerial.h (`arduino/ArduinoCore-avr` 1.8.8)](https://raw.githubusercontent.com/arduino/ArduinoCore-avr/1.8.8/cores/arduino/HardwareSerial.h) for exact AVR core function signatures
- HC-SR04: [Elecfreaks HC-SR04 Ultrasonic Ranging Module Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) for 10 us trigger pulse, 2–400 cm range, `uS / 58 = cm` formula, and >60 ms measurement cycle recommendation
- `arduino-cli` 1.6.0: local `~/bin/arduino-cli compile --help` for `-b arduino:avr:uno`, `--warnings all`, and `--clean` flags

**Not confirmed**
- Runtime execution and live serial I/O on physical Arduino Uno + HC-SR04 hardware could not be tested in this environment (only compilation for `arduino:avr:uno` was verified).
````
