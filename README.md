# Open LED Race

A minimalist multiplayer car racing game played on a single addressable LED
strip (WS2812 / WS2813). Each "car" is a colored dot moving along the strip;
players tap their button to accelerate. Physics (friction, gravity/ramps),
pit-lane boxes, a battery mode, and an auto-play demo mode are all supported.

- **Firmware version:** 0.9.9
- **License:** GPLv3
- **Upstream project:** https://gitlab.com/open-led-race/olr-arduino
- **Original idea / 2-player code:** Gerardo Barbarov (Arduino Day Seville 2019)

## Hardware

| Function            | Pin        | Notes                                   |
| ------------------- | ---------- | --------------------------------------- |
| LED strip data (DI) | `PIN_LED` (D2)   | via ~500 ohm series resistor      |
| Loudspeaker         | `PIN_AUDIO` (D3) | via ~2 uF capacitor               |
| Player 1 button     | `A2`       | to GND (uses `INPUT_PULLUP`)            |
| Player 2 button     | `A0`       | to GND                                  |
| Player 3 button     | `A3`       | to GND                                  |
| Player 4 button     | `A1`       | to GND                                  |

Wiring diagrams and all compile-time hardware options are documented in
`olr-settings.h`. Up to `MAX_PLAYERS = 4` controllers are supported.

## Dependencies

- [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) library
- `EEPROM` (bundled with the Arduino core)

## Build & Flash

1. Open `open-led-race.ino` in the Arduino IDE (or use `arduino-cli`).
2. Install the **Adafruit NeoPixel** library.
3. Select your board (e.g. Arduino Nano/Uno) and port.
4. Compile and upload.

## Project Structure

| File                 | Purpose                                                        |
| -------------------- | -------------------------------------------------------------- |
| `open-led-race.ino`  | Main sketch: `setup()`/`loop()`, race state machine, LED/sound drawing, serial command parser |
| `open-led-race.h`    | Race phases enum, serial protocol types (`ack_t`, `race_t`)    |
| `olr-lib.c/.h`       | Portable game/physics library: cars, tracks, ramp, box, battery |
| `olr-controller.c/.h`| Button input handling (digital / analog / demo modes)          |
| `olr-param.c/.h`     | Configuration struct, defaults, bit-mapped option flags        |
| `olr-settings.h`     | Compile-time hardware setup: pins, colors, delays              |
| `SerialCommand.*`    | Serial command receive/send helper                             |
| `SoftTimer.*`        | Non-blocking (millis-based) timer helper                       |

## Gameplay Modes

- **Standalone race** — default; board runs the race locally.
- **Demo mode** — auto-plays after a period of controller inactivity
  (`INACTIVITY_TIMEOUT_DELAY`), exits when any player presses a button.
- **Network / relay race** — driven by a host program over serial.

Optional features (configurable via serial protocol or button-on-reset):
physics/slope ramp, pit-lane boxes, battery mode, autostart, 2-4 players.

## Configuration

Settings are stored in EEPROM and configured at runtime through a serial
command protocol (115200 baud). See the `manageSerialCommand()` function in
`open-led-race.ino` for the full command set (e.g. `T` track length, `A` ramp,
`B` box, `E` battery, `K` physics, `Q` query config, `D` load defaults,
`W` write to EEPROM).

## Changelog

### Local changes (this repository)

- **Demo-mode inactivity timeout reduced from 300 s to 60 s.**
  `INACTIVITY_TIMEOUT_DELAY` in `olr-settings.h` changed `300` -> `60`, so the
  board now enters demo mode after 1 minute of controller inactivity instead of
  5 minutes. (Compile-time setting; requires re-flashing.)
- **Added in-game reset gesture.** Holding **all active controllers** down
  simultaneously for `RESET_HOLD_DURATION` (default 5 s) restarts the current
  race (back to the READY/countdown phase). Implemented non-blocking via a
  `SoftTimer`, so it does not affect game performance. Ignored in demo mode
  (a press already exits demo) and during serial CONFIG. New constant
  `RESET_HOLD_DURATION` in `olr-settings.h`; logic in
  `check_reset_gesture()` / `reset_race()` / `all_players_active()` in
  `open-led-race.ino`.
- **Added `.gitignore`** for Arduino build artifacts and OS/editor files.
- **Added this `README.md`.**

### Upstream

- `0.9.9` — baseline imported into this repository. Maintained by LucaBuka,
  Gerardo Barbarov, and Angel Maldonado.
