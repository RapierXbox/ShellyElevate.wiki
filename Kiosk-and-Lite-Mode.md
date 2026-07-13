# Kiosk & Lite Mode

ShellyElevate is built to behave like an appliance: turn the device on, the dashboard comes up, and it stays up. That's a few separate moving parts underneath: a watchdog service, a boot receiver, a crash handler, and a couple of behaviour modes. This page covers what each of them does, and how "Lite Mode" peels off the WebView for people who want to keep the hardware bits but use a different dashboard app.

## The kiosk watchdog

There's a foreground Android service (`KioskService`) that runs from boot until shutdown. It does two things:

- **Keeps the process alive.** A foreground service with a persistent low-importance notification ("Kiosk running") is the standard way to stop Android from killing a background process. The notification is intentionally boring.
- **Makes sure the right activity is on top.** Every 30 seconds it checks which activity is foreground. If it's not ShellyElevate (and not its own settings screen), it relaunches `MainActivity`. This catches the launcher coming back, accidental home presses, and the occasional Android task-stack weirdness.

The 30-second loop is also when it re-evaluates whether the HTTP server should be on, so toggling that setting takes effect within half a minute.

## Starting on boot

A `BootReceiver` listens for the system's `BOOT_COMPLETED` broadcast and:

1. Starts `KioskService` so the watchdog is running before the user does anything.
2. Launches `MainActivity` (unless [Lite Mode](#lite-mode) is on).

For this to actually fire, the app needs to have been launched at least once after install. Android requires a first manual launch before it'll deliver BOOT_COMPLETED to a new app. That's why the install steps in [Installation](Installation) have you launch the app explicitly.

## Crash recovery

ShellyElevate installs a global uncaught-exception handler. When something blows up:

1. The stack trace is appended to `<filesDir>/crash_log.txt` with a timestamp.
2. If that file gets larger than 512 KB, it's rotated to `crash_log.prev.txt` so you keep one generation of history.
3. A 2-second alarm is scheduled with the system AlarmManager to relaunch `MainActivity`.
4. The process exits with code 10.

A few seconds later, the app is back. From the user's perspective it looks like a brief flash and the dashboard reloads.

If the app crashes repeatedly in a short window (more than a handful of times within a minute), the handler stops relaunching. That's deliberate: a crash that happens on every startup would otherwise relaunch every two seconds forever, pinning the CPU and churning the log. In that state the device sits idle instead — reboot it or fix the cause, and it starts clean again. Lite Mode is also honored here, so a crash in Lite Mode doesn't force the WebView activity back up.

If you suspect crashes, the log is reachable via `adb`:

```bash
adb shell cat /data/data/me.rapierxbox.shellyelevatev2/files/crash_log.txt
```

## WebView crash recovery

Separately, the Chromium renderer the WebView uses can also crash without killing the whole app. That's handled by `MainActivity.onRenderProcessGone()`:

- The dead WebView is destroyed.
- A fresh WebView is built in the same container, with the same settings.
- The offline page is loaded first (rather than re-trying the dashboard URL). This avoids a hot-loop where the same URL crashes the renderer over and over.

Tap to reload, or the WebView will pick up after the next settings-change broadcast.

## The 10-tap gesture

When the WebView is running fullscreen, the only way back into settings (short of `adb` or HTTP) is the tap gesture. The implementation has two invisible overlays: a thin strip on the left edge and another on the right.

You have to tap the **left** edge 10 times, then the **right** edge 10 times. Tapping right first does nothing. This is intentional, so accidental brushing along one edge doesn't open settings.

If you forget the gesture, the easier paths are:

- `adb shell am start -n me.rapierxbox.shellyelevatev2/.SettingsActivity`
- `curl http://<device-ip>:8080/settings` (read) or `POST /settings` (write).

## Network handling on first load

If Wi-Fi isn't connected yet by the time the WebView wants to load, you'll see an offline page. ShellyElevate retries automatically: 2s, 4s, 8s, 16s, then 30-second polling once the exponential backoff caps out. As soon as the network comes up, the WebView reloads the configured URL. Nothing to do.

## Sleep optimization

An always-on wall panel spends most of its life asleep, so there's an optional power-saving knob for that idle time: `sleepOptimizationLevel` (0/1/2, set in settings or over the API). It only kicks in while the screensaver is active, and unwinds the moment the screen wakes.

| Level | What happens while asleep |
|---|---|
| 0 — none | Nothing extra. The screensaver runs as-is. |
| 1 — standard | The WebView is paused (timers stopped, taken off-screen) and the CPU governor is dropped to a low-power profile. Biggest single win for heat and power; the dashboard resumes instantly on wake. |
| 2 — aggressive | Everything from standard, plus the background integrations slow down — MQTT publishes drop to a longer interval and Bluetooth/voice back off. Best for the lowest idle draw; costs you some MQTT freshness while the panel is asleep. |

The always-on display screensaver (see [Screensavers](Screensavers)) is a special case: it keeps the dashboard visible, so it isn't paused the way the other modes are.

## Lite Mode

Some people want the hardware bits (temperature, humidity, relays, button events over MQTT) but would rather run [Fully Kiosk Browser](https://www.fully-kiosk.com/), the HA Companion app, or WallPanel for the actual dashboard.

That's what Lite Mode is for. Set `liteMode: true` and the next time the device boots:

- The WebView never starts.
- The KioskService still runs, but it doesn't try to bring MainActivity to the foreground.
- The HTTP server, MQTT publishing, sensor reading, relay control, and Bluetooth proxy all keep working.
- The JavaScript interface is naturally unavailable, since there's no WebView.

To turn it on without going through the UI:

```bash
curl -X POST http://<device-ip>:8080/settings \
  -H "Content-Type: application/json" \
  -d '{"liteMode": true}'
```

Then `adb reboot` (or just kill the MainActivity, it won't come back).

Lite Mode is a one-way knob in the sense that to turn it back off, you need either the gesture (which requires the WebView to be running), `adb`, or the HTTP API. Don't lose your device's IP.

## Permissions that matter

A few permissions are worth knowing about; the rest are routine. Full list lives in the AndroidManifest.

| Permission | Why |
|---|---|
| `WRITE_SETTINGS` | Disable auto-brightness and set the brightness from the app. Granted via `appops set ... WRITE_SETTINGS allow` during install. |
| `RECEIVE_BOOT_COMPLETED` | Auto-start on boot. |
| `RECORD_AUDIO` | Voice assistant. |
| `BLUETOOTH_SCAN` + `ACCESS_FINE_LOCATION` | Bluetooth proxy. |
| `SYSTEM_ALERT_WINDOW` | The floating "back" button overlay when ShellyElevate isn't the foreground app. |

The `dumpsys deviceidle whitelist` step from [Installation](Installation) isn't a permission as such, but it stops Android's battery saver from suspending the service when nothing's happening for a while. Strongly recommended.
