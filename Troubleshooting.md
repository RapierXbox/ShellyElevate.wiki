# Troubleshooting

The questions and gotchas that come up most often. If yours isn't here, the [issue tracker](https://github.com/RapierXbox/ShellyElevate/issues) is the right place. Please check first that you've covered the basics in [Installation](Installation) and [First-Time Setup](First-Time-Setup).

## Setup & startup

**`adb devices` shows nothing.**
USB debugging probably isn't on. The display has to be in developer mode first; see the tap sequence in [Installation](Installation#1-unlock-developer-mode). Also: not every USB-C cable carries data. If a known-good cable doesn't show up either, try a different USB port (some hubs misbehave).

**The app installs but doesn't start on boot.**
Android requires you to launch a freshly installed app once manually before it'll deliver BOOT_COMPLETED to it. Run `adb shell am start -n me.rapierxbox.shellyelevatev2/.MainActivity` once, then reboot.

**On reboot, the stock Shelly app keeps coming back.**
The stock app is the default launcher. Install Ultra Small Launcher (or any small launcher) and set it as default. See [Installation step 6](Installation#6-optional-replace-the-launcher). Without that, Android home-presses go back to Shelly.

**The HTTP API returns "Please wait N seconds before rebooting".**
Reboot has a 20-second cooldown from startup, on purpose, so a boot-crash loop doesn't keep restarting the device. Wait it out.

**The display is on the wall and I can't reach it with a cable.**
Turn on **ADB over WiFi** in settings (or set `adbWifiEnabled: true` over the [HTTP API](HTTP-API#settings-management)), then `adb connect <device-ip>:5555`. It stays enabled across reboots. Turn it back off when you're done — it's unauthenticated. If you can't get into settings at all, the HTTP API on port 8080 is the other way in.

## WebView & display

**WebView shows "offline" instead of my dashboard.**
- The URL is missing or wrong. Check it under settings.
- The device hasn't connected to Wi-Fi yet. ShellyElevate retries automatically; give it 30s.
- HA is on HTTPS with a self-signed certificate. Turn on **Ignore SSL Errors**.
- HA is reachable from your laptop but not from the display. Check that you're using the right local IP / hostname and that nothing's firewalling between the display and HA.

**The screen goes dark and won't wake.**
First: has the screensaver kicked in? Touch the screen, see if it wakes up. If not, you can wake it remotely:

```bash
curl -X POST http://<device-ip>:8080/device/wake
```

If that does nothing, the WebView may have crashed. Tap the screen a few times; the auto-recovery should kick in.

**Brightness doesn't change.**
The `WRITE_SETTINGS` AppOp probably wasn't granted during install:

```bash
adb shell appops set me.rapierxbox.shellyelevatev2 WRITE_SETTINGS allow
```

Then restart the app. If automatic brightness isn't reacting, double-check there's actually a light sensor (every model has one) and check the lux value over the API:

```bash
curl http://<device-ip>:8080/device/getLux
```

If you get a value but the brightness still doesn't change, the floor (`minBrightness`) might be set very high.

**I can't get back into settings.**
Three options:
- Tap **left** edge 10 times, then **right** edge 10 times. Order matters.
- `adb shell am start -n me.rapierxbox.shellyelevatev2/.SettingsActivity`
- `curl http://<device-ip>:8080/settings` reads everything; `POST` to write.

## MQTT

**The display connects but no entities appear in Home Assistant.**
- `mqttHomeAssistantDiscovery` might be off. Check in settings.
- HA's MQTT integration isn't using the same broker. Verify under HA > Devices & Services > MQTT.
- An old retained discovery message under a different device ID is still on the broker. The previous device is still in HA, showing offline. Delete it from HA's device list.
- HA's discovery prefix isn't `homeassistant`. ShellyElevate publishes to that prefix and it isn't currently configurable.

**MQTT keeps disconnecting.**
- Make sure broker, username and password are all filled in. Empty username or password makes ShellyElevate refuse to connect at all.
- The broker's address needs to include scheme if using TLS, e.g. `ssl://broker:8883`. Plain TCP is the default.
- Watch the logs: `adb logcat | grep -i mqtt`.

**Sensor values arrive, but commands don't do anything.**
Two common causes:
- You're publishing to the wrong device ID. The default ID is `shellyelevate-XXXX` (random suffix). Subscribe to `shellyelevatev2/#` first to confirm what your device is actually called.
- The retained state on the broker has the device's old ID and you're publishing to the new one.

## Voice assistant

**Wake word doesn't trigger.**
- Is the model file actually present? The settings screen shows the model status. If it says "File not found", the path the app is looking at is shown right above; drop your `.tflite` there.
- Is the VAD model downloaded? Without it, you get more false positives but the wake should still work. With it, the wake is gated on speech-like audio. Re-enabling wake-word detection retries the download.
- Sensitivity may be too low. Bump it up and watch the score bar (`voiceScoreBarEnabled`).

**Authentication fails.**
The error reads "Authentication failed, check your Long-Lived Access Token". Create a new token in HA > Profile > Security > Long-Lived Access Tokens, and paste it back into ShellyElevate.

**The assistant talks back but I never hear it.**
Media has to be enabled (`mediaEnabled: true`) and system volume needs to be set. The whole TTS path goes through the media player.

## Bluetooth proxy

**HA doesn't auto-discover the proxy.**
- The display and HA need to be on the same broadcast domain. mDNS doesn't usually cross VLANs.
- Try adding it manually: HA > Devices & Services > ESPHome > `<device-ip>:6053`, no encryption key.

**Devices show up sporadically.**
BLE range is short (10 to 20 m through walls). One proxy per room is the rough rule of thumb. If you have a small flat, you may not need more than one, but a wall display behind a metal-backed mirror will hear almost nothing.

## App crashes

**The app crashes on boot.**
Check the crash log:

```bash
adb shell cat /data/data/me.rapierxbox.shellyelevatev2/files/crash_log.txt
```

If it's an older crash that's been auto-recovered from, you'll also have `crash_log.prev.txt` from the previous rotation.

**Memory pressure.**
These devices are tight on RAM. Check usage:

```bash
curl http://<device-ip>:8080/device/free
```

If "Mem free" is consistently in the single-digit MiB range, consider disabling features you're not using. Voice assistant, Bluetooth proxy and a heavy HA dashboard are the main consumers.

## Hardware-specific

**Temperature reads too high.**
The per-model offset already accounts for normal device heat, but if you have something else pushing CPU temperature up (voice plus BT proxy plus heavy WebView), the SHT3x reads warmer than the room. Enable the [dynamic temperature offset](Configuration-Reference#temperature-compensation) and start with `baseline=40, k=0.3`. Tune from there. Turning on `publishThermalSensors` exposes the raw thermal-zone readings to HA so you can graph them while tuning.

**Relay doesn't switch.**
- For V2 models (XL, XLi, U1, X2i, D1), the relay path goes through `setprop` and an init.rc script. If that's failing, ShellyElevate falls back to writing `/sys/class/strelay/relay1` directly. Logcat will tell you which path won.
- On XL/XLi specifically, the hardware relay logic is inverted in firmware, but that's handled internally, so from the API you shouldn't notice.

**Proximity doesn't wake the screen.**
- Confirm the model actually has a proximity sensor. See [Supported Devices](Supported-Devices).
- Check that `wakeOnProximity` is on (it's force-disabled on models without the sensor).
- On the X2i, proximity comes through gpio_keys rather than the Android sensor API. If the JNI input library failed to load, the firmware falls back to spawning `getevent`. Works, but slower. `adb logcat | grep -i InputMonitor` will tell you which path is active.

---

When in doubt, `adb logcat` is your friend. ShellyElevate writes useful tags for most subsystems:

```bash
adb logcat | grep -i -E 'ShellyElevate|MQTT|Voice|BluetoothProxy|ScreenSaver|Brightness'
```

And if you've checked everything and it's still misbehaving, file an issue. Include your device model (the SKU from the back of the unit), the app version (visible in settings or at the `/` API endpoint), and the relevant logcat excerpt.
