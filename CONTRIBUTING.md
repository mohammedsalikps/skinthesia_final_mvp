# Contributing to Skinthesia

This repository holds the Skinthesia MVP: the Android app (`app/`), the ESP32 probe firmware
(`firmware/esp32-probe/`) and the probe bench tool (`tools/probe-cli/`). The code is proprietary
(see [Licence](README.md#licence)); contributions are by arrangement with the maintainer.

## Set up

- **Android app:** a current Android Studio release (bundles JDK 17+) and Android SDK 36.
  `./gradlew assembleDebug` builds the debug APK. See [README: Getting started](README.md#getting-started).
- **Firmware:** Arduino IDE or `arduino-cli` with the ESP32 core and the SparkFun MAX3010x library.
  See [firmware/esp32-probe/README.md](firmware/esp32-probe/README.md).
- **Probe CLI:** Python 3, standard library only. See [tools/probe-cli/README.md](tools/probe-cli/README.md).

## Before you open a pull request

Run the checks for the part you changed. CI (`.github/workflows/ci.yml`) runs the same steps,
except the device tests and lint.

```bash
# Android app
./gradlew testDebugUnitTest            # JVM unit tests
./gradlew assembleDebug                # debug build
./gradlew lintDebug                    # static analysis (not run in CI)
./gradlew connectedDebugAndroidTest    # Compose UI tests; needs a device or emulator (not run in CI)

# Firmware
arduino-cli compile --fqbn esp32:esp32:esp32 firmware/esp32-probe/SRC_CODE

# Probe CLI: smoke test against the built-in emulator (no hardware needed)
cd tools/probe-cli
python -m py_compile probe_cli.py
python probe_cli.py emulate --port 5055 &
python probe_cli.py read --host 127.0.0.1 --port 5055 --sebum
python probe_cli.py send --host 127.0.0.1 --port 5055 TEST_PH
```

## Ground rules

- **Keep the implementation status honest.** If a component is a simulator, a rule-based stand-in
  or returns a placeholder value, say so in the app and in the
  [README status table](README.md#implementation-status). Analysis output is a visual estimate and
  tracking indicator, not a medical diagnosis.
- **No secrets or personal data.** Signing keystores, credentials, and photographs or measurements
  of real people do not belong in the repository.
- **Protocol changes touch three places.** A change to the app-to-probe protocol must be made in the
  firmware, the app's transport and the probe CLI together, and recorded in
  [docs/PROBE_PROTOCOL.md](docs/PROBE_PROTOCOL.md).
- Keep each pull request to one change and describe what was tested and on which hardware, if any.

## AI-assisted development

Parts of this project are developed with [Claude Code](https://claude.com/claude-code). AI-assisted
commits carry a `Co-Authored-By: Claude` trailer, and all changes are reviewed by the maintainer
before they are merged.
