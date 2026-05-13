# Bluetooth Proxy

Home Assistant supports passive BLE scanning via "Bluetooth Proxies", usually ESPHome devices that sit somewhere in the building and forward BLE advertisements over the network. ShellyElevate can act as one of those, using the wall display's onboard Bluetooth radio. No extra ESPHome device needed.

This is handy because BLE has a short range (10 to 20 meters in a building with walls) and most homes need one proxy per room or floor for things like room presence trackers, BLE thermometers, etc. If you already have a wall display in every room...

## What it does (and doesn't)

It does:

- Passive BLE scanning. Every advertisement seen on the air (Govee thermometers, BTHome sensors, room presence beacons, Shelly BLU devices) is forwarded to HA.
- Auto-discovery via mDNS. HA finds it on its own.
- Speaks the same ESPHome native API as a real ESPHome BT proxy, so HA treats it identically.

It doesn't:

- **Active scanning.** Devices that need to be polled (some Govee models that respond to a read, BLU lights you want to control) aren't supported. Only the ones that broadcast freely.
- **Multiple HA clients at once.** ESPHome's native API is one-client-at-a-time. If HA reconnects, the new connection bumps the old session.
- **Use Noise encryption.** Plaintext only. Fine on a LAN, don't expose port 6053 to the internet.

## Turning it on

In settings:

- `bluetoothProxyEnabled = true`
- `bluetoothProxyName`: optional, just the display name HA will use. Default `ShellyElevate`. Trim whitespace; HA's discovery doesn't like leading spaces.

That's it. The proxy starts listening on port **6053** and announces itself via mDNS as `_esphomelib._tcp`.

## Adding it to Home Assistant

If everything's on the same network, HA usually discovers it within a minute and shows a card on **Settings > Devices & Services**: "ESPHome device discovered." Click through and add it.

If autodiscovery doesn't fire, you can add it manually:

- HA > Settings > Devices & Services > Add Integration > **ESPHome**
- Host: `<device-ip>:6053`
- No encryption key. Leave that blank.

The strings.xml hint in the app mirrors this: `Add to HA > ESPHome > <device-ip>:6053`.

## What HA sees

ShellyElevate reports itself with these attributes (mostly cosmetic, but useful to know):

| Field | Value |
|---|---|
| API version | 1.10 |
| Board | `android-bt-proxy` |
| Firmware version | `2026.4.0` (hardcoded, not the app version) |
| Bluetooth proxy version | 2 (passive scan only) |
| Device name | whatever you set in `bluetoothProxyName` |

The firmware version being hardcoded is a workaround. HA uses it to figure out which proxy features are supported, and ShellyElevate reports a version that matches its actual capabilities.

## Permissions

The proxy needs the `BLUETOOTH_SCAN` and `ACCESS_FINE_LOCATION` permissions to read advertisements. Both are granted by `adb install -g` during normal setup. Location permission is there because Android historically treated BLE scanning as a location-adjacent permission. It doesn't actually use GPS.

## "It's added but no devices show up"

A few things:

- **Range.** Stand right next to a BLE device you know is broadcasting (a flower sensor, a thermometer) and see if it shows up. If yes, your other devices are out of range of this particular proxy.
- **Android's 5-scans-per-30-seconds throttle.** Android limits how often an app can restart a scan. The proxy keeps a single scan running continuously and queues writes to avoid hitting this, but if other apps are also using Bluetooth, you may run into it.
- **HA's bluetooth integration not picking up the proxy.** Make sure HA > Settings > Devices > ESPHome shows the device as connected. If it shows "offline", the network path or the Android battery saver might be cutting the connection. See [Kiosk & Lite Mode](Kiosk-and-Lite-Mode) for the deviceidle whitelist.
- **Only one HA can use a proxy at a time.** If you have two HA instances or a dev environment, only the most recent connection works.

[Troubleshooting](Troubleshooting) has the broader checklist.
