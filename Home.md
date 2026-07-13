# ShellyElevate Wiki

Welcome. This is the long version of the documentation. The [README](https://github.com/RapierXbox/ShellyElevate) is intentionally short.

If you're new here, the path is roughly:

1. Check that your device is on the [Supported Devices](Supported-Devices) list.
2. Follow [Installation](Installation) to get the APK onto your display.
3. Run through [First-Time Setup](First-Time-Setup) to point it at Home Assistant (or whatever else).
4. From there, pick the integration that fits your setup.

## Setup

- **[Supported Devices](Supported-Devices)**: every Shelly Wall Display model, what hardware they have, what works.
- **[Installation](Installation)**: developer mode, ADB, sideloading the APK, permissions.
- **[Jailbreak](Jailbreak)**: the harder route via UART (soldering) or MTKClient. Only needed on the original Stargate and a few locked builds.
- **[First-Time Setup](First-Time-Setup)**: first launch, how to get back into settings, what the bare minimum config is.
- **[Updating](Updating)**: reinstalling, the in-app updater, and the WebView update on Stargate.
- **[Configuration Reference](Configuration-Reference)**: every setting key, what it does, the default. The one to bookmark.

## Talking to it

- **[Home Assistant Integration](Home-Assistant-Integration)**: MQTT auto-discovery, what entities appear in HA, automation examples.
- **[MQTT](MQTT)**: the full topic structure if you're not using HA's auto-discovery (or you're using ioBroker, etc.).
- **[HTTP API](HTTP-API)**: REST on port 8080. Every endpoint, with curl examples.
- **[JavaScript Interface](JavaScript-Interface)**: for when you want your dashboard page to read sensors or flip relays directly.

## Features

- **[Screensavers](Screensavers)**: types, idle timeout, wake-on-proximity, touch-to-wake.
- **[Voice Assistant](Voice-Assistant)**: Home Assistant Assist pipeline, wake word detection, model handling.
- **[Bluetooth Proxy](Bluetooth-Proxy)**: pretend to be an ESPHome BT proxy for HA.
- **[Kiosk & Lite Mode](Kiosk-and-Lite-Mode)**: the watchdog, auto-start on boot, crash recovery, and how to run without the WebView at all.

## Reference

- **[Hardware Reference](Hardware-Reference)**: how the sensors, relays, buttons, brightness and dimmer actually work under the hood. Useful if something's off.
- **[Building from Source](Building-from-Source)**: gradle, devcontainer, the GitHub Actions release flow.
- **[Troubleshooting](Troubleshooting)**: the questions that keep showing up.

---

Original project by [RapierXbox](https://github.com/RapierXbox). Maintained with great help from [dbochicchio](https://github.com/dbochicchio). [Report issues here](https://github.com/RapierXbox/ShellyElevate/issues).
