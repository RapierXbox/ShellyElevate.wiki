# Home Assistant Integration

The path most people are here for. If MQTT is enabled and `mqttHomeAssistantDiscovery` is on (both true by default once you've filled in the broker), the device shows up in Home Assistant on its own. No YAML, no manual entity setup.

This page covers what entities you get, how the discovery works, and a few automation patterns that show up often. The raw MQTT topics are in [MQTT](MQTT) if you want to dig deeper.

## Setting it up

You need:

- An MQTT broker that both HA and the display can reach.
- The MQTT integration enabled in Home Assistant.
- ShellyElevate's MQTT settings filled in: broker, port, username, password.

Username and password are mandatory. ShellyElevate refuses to connect with blank credentials. If your broker allows anonymous access, give it a throwaway user anyway.

On the next reconnect (or right away if it's already connected), the display publishes a discovery blob and HA picks it up. You'll find it under **Settings > Devices & Services > MQTT** as a new device named after the MQTT client ID (default: `shellyelevate-XXXX`).

## What entities you get

The exact set depends on which model you have. Entities only appear for hardware that's actually present.

| Entity | Always there | Notes |
|---|---|---|
| Temperature sensor | yes | °C, calibrated per model |
| Humidity sensor | yes | %, calibrated per model |
| Light sensor | yes | lux |
| Proximity sensor | only with proximity hw | cm |
| Screen brightness | yes | a **number** (0-255), settable from HA — not just a readout |
| Night mode switch | yes | red-channel night tint |
| Sleeping binary sensor | yes | screensaver on/off |
| Relay switch(es) | by model | 0, 1 or 2 |
| Input(s) | by model | wired switch terminal on the back, as a **binary sensor** (`PRESS`/`RELEASE`) |
| Touch buttons | XL / XLi only | event entities, short/long/double/triple |
| Power button event | V2 models | same press types |
| Power button last-press timestamp | V2 models | useful for "X seconds since press" automations |
| Wake / Sleep / Reboot buttons | yes | one-shot HA buttons |
| Refresh Webview button | yes | reloads the dashboard |
| Swipe event | yes | one event entity, fires on detected swipe |
| Dimmer light | if dimmer attached | as a brightness-controlled HA light |
| Voice assistant status / mute / listen | only if voice enabled | mute is a switch; see [Voice Assistant](Voice-Assistant) |
| Thermal zones | only if `publishThermalSensors` is on | one sensor per zone |

## How discovery works

ShellyElevate publishes a single, device-scoped discovery blob to:

```
homeassistant/device/<deviceId>/config
```

That's the "MQTT v5 device-level" discovery format: one retained message that describes every entity at once. On a clean shutdown or if you disable HA discovery, ShellyElevate clears that topic by publishing an empty payload to it, so HA forgets the device.

Every entity shares an availability topic tied to the device's last-will (`shellyelevatev2/<id>/status`). When the display drops off the network, the broker publishes `offline` on its behalf and all of the device's entities go **unavailable** in HA, instead of sitting there showing stale values. They come back to `online` on reconnect.

If HA restarts, it broadcasts on `homeassistant/status` with payload `online`. The display picks that up and republishes everything (discovery plus current state), so HA never has stale entities.

## Automation examples

A few patterns that come up a lot. Replace `shellyelevate-a3f2` with your device ID.

### Toggle a light when a touch button is pressed

```yaml
automation:
  - alias: Wall Display - kitchen light on B1
    trigger:
      - platform: mqtt
        topic: shellyelevatev2/shellyelevate-a3f2/button/1
    condition:
      - "{{ trigger.payload_json.event_type == 'short' }}"
    action:
      - service: light.toggle
        target: { entity_id: light.kitchen }
```

You can also trigger off the HA Event entity directly, which works the same way without the JSON template.

### Wake the screen when a PIR fires

```yaml
automation:
  - alias: Wake display on motion
    trigger:
      - platform: state
        entity_id: binary_sensor.hallway_motion
        to: "on"
    action:
      - service: mqtt.publish
        data:
          topic: shellyelevatev2/shellyelevate-a3f2/wake
```

Or use the **Wake** button entity HA already created. Same effect.

### Turn off the dashboard at night

```yaml
automation:
  - alias: Dashboard sleep at midnight
    trigger:
      - platform: time
        at: "00:00:00"
    action:
      - service: mqtt.publish
        data:
          topic: shellyelevatev2/shellyelevate-a3f2/sleep
```

### Climate compensation from the built-in temperature sensor

The display's temperature sensor reads room temperature, after the per-model offset (and any [dynamic offset](Configuration-Reference#temperature-compensation) you've configured). Useful as a secondary source for a climate setup:

```yaml
automation:
  - alias: Cool when room hot
    trigger:
      - platform: mqtt
        topic: shellyelevatev2/+/temp
    condition:
      - "{{ trigger.payload | float > 25 }}"
    action:
      - service: climate.set_temperature
        target: { entity_id: climate.living_room }
        data:
          temperature: 22
```

### Reload the dashboard when the HA dashboard config changes

If you edit a Lovelace dashboard and want the wall display to pick it up without walking over to it:

```yaml
service: mqtt.publish
data:
  topic: shellyelevatev2/shellyelevate-a3f2/refresh_webview
```

You can wire that into a `homeassistant.event` listener for `lovelace_updated` if you really want it automatic.

## "It connects but no entities appear"

Most common causes:

- `mqttHomeAssistantDiscovery` is off. Check in settings.
- HA's MQTT integration isn't using the same broker as the display. Look at the device under HA > Devices > MQTT and at the display's MQTT settings.
- HA's discovery prefix isn't the default `homeassistant`. The app publishes to `homeassistant/device/...` and that's not currently configurable from the app side.
- The retained discovery message from a previous client ID is still on the broker. If you renamed the device or changed the client ID, the old device sticks around in HA with a `-offline` status. Delete it from HA's device list.

More in [Troubleshooting](Troubleshooting).
