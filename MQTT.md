# MQTT

If you're using Home Assistant, you probably want [Home Assistant Integration](Home-Assistant-Integration) instead; it covers the auto-discovery side and includes automation examples. This page is the underlying topic structure, useful if you're on ioBroker, plain Mosquitto with your own scripts, or anything that isn't HA.

## Connecting

ShellyElevate uses MQTT v5. The four things you need to fill in are broker, port, username, and password. All of them are required, the client refuses to connect if any is empty. There's no TLS-specific config in the app, so if you need TLS you'd encode it in the broker URL (e.g. `ssl://broker:8883`).

Settings keys are in [Configuration Reference](Configuration-Reference#mqtt).

A **last-will** is set up so the broker reports the device as `offline` if it disappears unexpectedly. On a clean disconnect, the app publishes `offline` itself before going away.

## Topic prefix and device ID

Every device-specific topic looks like:

```
shellyelevatev2/<deviceId>/...
```

The `<deviceId>` is the MQTT client ID. By default it's auto-generated as `shellyelevate-XXXX` (four random hex chars) the first time the app starts. You can change it in settings if you want something memorable like `shellyelevate-livingroom`.

Two topics are *not* device-scoped:

- `shellyelevatev2/update`: send any payload, every ShellyElevate on the broker re-publishes its state.
- `homeassistant/status`: the app subscribes to this so it can re-send discovery if HA restarts.

## Published topics (device to broker)

All topics are under `shellyelevatev2/<id>/`.

### Sensors

| Topic | Payload | When |
|---|---|---|
| `temp` | `23.5` (°C) | every 30s and on connect |
| `hum` | `45.2` (%) | every 30s and on connect |
| `lux` | `120.5` | on change |
| `proximity` | `5.0` (cm) | on change, models with proximity only |
| `bri` | `200` (0-255) | on change, rate-limited to 1/500ms |

If `publishThermalSensors` is on, you also get one topic per Android thermal zone:

```
thermal/<zone_type>      42.7
```

These are the raw SoC/board temperatures, mostly useful for tuning the [dynamic temperature offset](Configuration-Reference#temperature-compensation).

### Switches & inputs

| Topic | Payload | When |
|---|---|---|
| `relay_state` | `ON` / `OFF` | on change |
| `relay_state_1` | `ON` / `OFF` | for models with a second relay |
| `switch_state` | `PRESS` / `RELEASE` | physical wired input on the back (`switch_state_1` for a second input) |
| `night_mode` | `ON` / `OFF` | red-channel night mode |
| `sleeping` | `ON` / `OFF` | screensaver on/off |

In Home Assistant the wired inputs come through as **binary sensors** (`PRESS`/`RELEASE`), not switches; the relays are the switch entities.

### Buttons & gestures

```
button/<n>      {"last_update": 1715600000000, "press_type": "short", "event_type": "short"}
power_button    same JSON shape
swipe_event     {"event_type": "swipe"}
```

`press_type` and `event_type` carry the same value, one of: `short`, `long`, `double`, `triple`. The duplication is intentional. HA's MQTT Event entity reads `event_type`, but other consumers may look at `press_type`.

Touch buttons (front bezel) only exist on XL/XLi. The wired power button exists on all V2 models.

### Lifecycle & meta

| Topic | Payload | When | Retained |
|---|---|---|---|
| `status` | `online` / `offline` | on connect / on disconnect | yes |
| `hello` | JSON device info blob | on connect, on update request | no |

### Dimmer (if attached)

| Topic | Payload |
|---|---|
| `dimmer` | `ON` / `OFF` |
| `dimmer_bri` | `0` to `100` |
| `dimmer_power` | `{"power": 31.2, "voltage": 230, "current": 0.135}` |

### Voice (if enabled)

| Topic | Payload |
|---|---|
| `voice/status` | `ready` / `muted` / `listening` / `answering` |
| `voice/mute` | `ON` / `OFF` |

## Command topics (broker to device)

Send any payload (or the specific one noted) to control the device.

| Topic | Payload | Effect |
|---|---|---|
| `relay_command` | `ON` / `OFF` | toggle relay 0 |
| `relay_command_1` | `ON` / `OFF` | toggle relay 1 |
| `dimmer_set` | `ON`, `OFF`, or `0` to `100` | dimmer control |
| `bri_set` | `0` to `255` | set the screen brightness |
| `night_mode_set` | `ON` / `OFF` | toggle night mode |
| `wake` | any | wake the screen |
| `sleep` | any | sleep the screen / start screensaver |
| `reboot` | any | reboot the device (20s startup cooldown applies) |
| `refresh_webview` | any | reload the page in the WebView |
| `update` | any | re-publish all state |
| `voice/trigger` | any | start a listen session |
| `voice/mute_set` | `ON` / `OFF` | mute / unmute voice |

The device only subscribes to the specific command topics above (plus `homeassistant/status`), not the whole `shellyelevatev2/#` tree, so it no longer receives and re-parses its own state publishes.

## A few quick examples

Subscribe to temperature updates from every device on the broker:

```bash
mosquitto_sub -h 192.168.1.50 -t 'shellyelevatev2/+/temp'
```

Turn on the relay:

```bash
mosquitto_pub -h 192.168.1.50 \
  -t 'shellyelevatev2/shellyelevate-a3f2/relay_command' -m 'ON'
```

Watch button presses:

```bash
mosquitto_sub -h 192.168.1.50 -t 'shellyelevatev2/+/button/#'
```

## Retained state

The `mqttRetainState` setting controls whether the state topics (`temp`, `hum`, `bri`, `relay_state`, etc.) get the retained flag. Event-like topics (`button`, `swipe_event`, `voice/*` triggers) are never retained, they're events, not state. The `status` topic is always retained.

## Working without Home Assistant

If you've turned off `mqttHomeAssistantDiscovery`, all the topics above still work exactly the same. Only the `homeassistant/device/<id>/config` discovery blob is skipped (and any previous one is cleared). This is the right mode for ioBroker, openHAB, NodeRED-only setups, or anyone writing their own consumer.

For HA users: [Home Assistant Integration](Home-Assistant-Integration) covers what entities appear automatically and a few automation patterns.
