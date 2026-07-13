# Screensavers

ShellyElevate ships with four screensaver modes. By default the screensaver is on and the idle timeout is 45 seconds.

## The four modes

You pick one with the `screenSaverId` setting (or via the spinner in the app):

| ID | Mode | What it does |
|---|---|---|
| 0 | **Screen off** | Turns the backlight all the way down. The lowest power state. |
| 1 | **Digital clock** | Big time display, nothing else. |
| 2 | **Digital clock + date** | Time plus the date in the device's locale. |
| 3 | **Always-on display (AOD)** | Keeps the dashboard on screen at a low, automatic brightness instead of a clock. The WebView stays visible but is only ticked briefly once a second to keep widgets current while holding power/heat down, so it's not paused the way the other modes pause it. Brightness is chosen automatically; `screenSaverMinBrightness` doesn't apply. |

The clock screensavers respect `screenSaverMinBrightness`. They don't need to be at full brightness, and most people drop them well below normal to avoid lighting up the room.

If you want something more elaborate (a photo frame, weather widget, an iframe), the right move is usually to build that into your dashboard and call `ShellyElevate.sleep()` and `wake()` from JavaScript. See [JavaScript Interface](JavaScript-Interface#screensaver). The built-in modes are deliberately minimal.

## When the screensaver kicks in

The display tracks the last "user interaction" event (touches, swipes, motion). After `screenSaverDelay` seconds with no activity, the screensaver starts. The minimum from the UI is 5 seconds; the API doesn't enforce that, but anything below a few seconds is going to fight with normal touch use.

The settings screen itself never triggers a screensaver. It forces full brightness while open so you can read it in any lighting.

## Wake triggers

The screen wakes up on any of these:

- **Touch.** Always.
- **Proximity**, if your model has a proximity sensor and `wakeOnProximity` is on (default true). The sensor fires when something gets within roughly 10% of its max range. After a proximity wake, the screen stays awake for `proximityKeepAwakeSeconds` regardless of touch. Useful so you can actually use the display when you approach it.
- **API calls.** `POST /device/wake` over [HTTP API](HTTP-API#screen) or the `wake` topic over [MQTT](MQTT#command-topics).
- **JavaScript.** `ShellyElevate.wake()` from inside the WebView.

The `touchToWake` setting controls whether touches wake the display from a fully-off state (vs only registering once it's already on).

## Keeping it awake on purpose

If you're playing a video, displaying an alarm, or showing something time-critical, you don't want the screensaver to interrupt. There are two ways to suppress it:

- **From the WebView**: `ShellyElevate.keepScreenAlive(true)`. See [JavaScript Interface](JavaScript-Interface#screensaver).
- **From outside**: `POST /device/wake` followed by repeated calls before the timer expires. This is hacky; prefer the JS approach if you can.

Don't forget to flip `keepScreenAlive(false)` back, or your display never sleeps again.

## How the proximity wake actually works

Two slightly different paths depending on the model:

- On models where Android exposes proximity as a regular sensor (most of them), the sensor's `onSensorChanged` fires near/far transitions and ShellyElevate broadcasts an internal "proximity updated" intent.
- On the X2i (and a few others), proximity comes through as keyboard events on `/dev/input/event4`: `KEY_F5` for near, `KEY_F6` for far. A small JNI helper reads these and feeds them into the same internal intent.

The threshold for "near" is 10% of the sensor's max range, or 0.5 cm, whichever is bigger. Only transitions trigger a wake; sitting close to the sensor for a long time doesn't continually re-fire it.

## Related settings

A summary, full details in [Configuration Reference](Configuration-Reference#screen-saver):

| Setting | Default | Notes |
|---|---|---|
| `screenSaver` | `true` | Master switch. |
| `screenSaverDelay` | `45` | Idle seconds before kicking in. |
| `screenSaverId` | `0` | 0 = off, 1 = clock, 2 = clock+date, 3 = AOD. |
| `screenSaverMinBrightness` | `48` | Brightness during the dimmed/clock modes (AOD ignores it). |
| `sleepOptimizationLevel` | `0` | Extra power saving while asleep. 0/1/2 = none/standard/aggressive. |
| `wakeOnProximity` | `true` | Only on models with the sensor. |
| `proximityKeepAwakeSeconds` | `30` | Keep-awake after a proximity wake. |
| `touchToWake` | (unset) | Whether touches wake from off. |
