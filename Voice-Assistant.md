# Voice Assistant

ShellyElevate can use the display's built-in microphone as a voice satellite for Home Assistant's [Assist](https://www.home-assistant.io/voice_control/) pipeline. It also does its own on-device wake-word detection, so you can say a hotword instead of tapping a button.

If you're new to HA Assist, the short version: HA runs the pipeline (speech-to-text, intent matching, text-to-speech), and the display streams audio to it and plays the response. ShellyElevate takes care of the streaming side, the wake word, and the chime sounds.

## What you need

- A working Home Assistant Assist pipeline (HA settings, then Voice assistants).
- A long-lived access token from HA (Profile, then Security, then Create Token).
- The microphone permission (granted automatically by `adb install -g`).
- Your WebView URL has to be set; voice uses the same URL.

Enable it under settings: turn on **Voice Assistant**, paste the token, optionally pick a pipeline. If the WebView URL field is empty, the toggle won't stay on.

## How a turn plays out

1. **Wake word detected** (or you press the trigger from MQTT or a button). The wake tone plays, a short 660Hz blip.
2. **Listening.** Mic opens, audio streams to HA at 16 kHz mono PCM.
3. **End of speech** is detected by either an ML voice-activity model (preferred) or an RMS heuristic (fallback). The end-of-listening tone plays at 440 Hz.
4. **Processing.** HA runs STT, intent matching, TTS. ShellyElevate fires MQTT events as the transcript and response come back.
5. **Speaking.** ShellyElevate plays back HA's TTS audio.
6. **Idle.** The wake detector restarts ~1.5s later so it doesn't trigger on its own playback.

There's a maximum listen length set by `voiceAssistantMaxRecordSeconds` (default 10s). If you go silent and the VAD never fires, the listen turn ends anyway and whatever was said gets sent.

## URL & auth details

The HA URL is taken from `webviewUrl`, with `/api/websocket` appended. The scheme is swapped: `https` becomes `wss`, `http` becomes `ws`. So if your WebView URL is `https://homeassistant.local:8123`, voice uses `wss://homeassistant.local:8123/api/websocket`. The token is sent in the standard HA auth handshake.

If auth fails, the error in the app reads "Authentication failed, check your Long-Lived Access Token". Tokens don't expire automatically, but they do get invalidated if you revoke them in HA.

The WebSocket stays open between turns. ShellyElevate doesn't tear it down after each request.

## Wake-word detection

ShellyElevate uses the [microWakeWord](https://github.com/esphome/micro-wake-word-models) model format, the same `.tflite` models that ESPHome's wake-word devices use. Models live at:

```
<app filesDir>/wakewords/<modelName>.tflite
```

The exact filesDir path is shown to you in the settings screen so you don't have to guess. You can also use the in-app picker, which pulls the official ESPHome model list from GitHub and downloads what you tap. Enable **Show experimental community models** to also pull in the TaterTotterson community repo, useful for German, Italian and various non-English wake words.

You can also import a custom `.tflite` from a local path (e.g. `/sdcard/Download/my_model.tflite`) and ShellyElevate will copy it into place. If a sibling `.json` config file exists, that gets imported too.

### Sensitivity & cooldown

| Setting | Effect |
|---|---|
| `voiceWakeSensitivity` | 0-100, default 50. 50 means "use the model's published threshold". Higher means more triggers (and more false positives). Lower is pickier. |
| `voiceWakeCooldownSec` | Minimum gap between consecutive wake-word fires. Default 5s. |

Internally the slider maps to a threshold delta of ±0.4 around the model's published cutoff. So a model with a default cutoff of 0.7 ends up using 0.3 (very loose) at sensitivity 100, and 1.1 (effectively off) at 0.

### The score bar

If you're tuning sensitivity or chasing false triggers, turn on `voiceScoreBarEnabled`. The detector then broadcasts the live averaged score against the current threshold, and a UI page can read this and draw a bar. There's nothing to look at by default; this is purely for diagnostics.

## VAD (voice activity detection)

There's a separate small `vad.tflite` model that handles two jobs:

1. **Gating the wake word.** Without it, the wake word can fire on non-speech sounds (TV, music, sneezes). With it, the wake detector ignores anything that doesn't sound like speech.
2. **Detecting end of speech during a listen turn.** Tells HA "I'm done talking, run the pipeline."

The first time you turn on wake-word detection, ShellyElevate downloads the VAD model automatically from the official ESPHome repo. If that download fails (for instance, the device's clock is wrong and the GitHub cert validation chokes), a dialog explains and you can retry. Without the VAD model, wake word still works, but it'll fire more easily on non-speech, and end-of-speech falls back to a simple RMS heuristic that's noticeably less reliable.

## Sounds

Two synthesized tones (no audio files):

| When | Tone |
|---|---|
| Wake word detected | 660 Hz, 0.8s, soft decay |
| End of listen turn | 440 Hz, 0.5s, faster decay |

Both are gated by `voiceWakeSoundEnabled` (default on). The end-tone only plays if speech was actually detected during the turn. Silent triggers don't beep at you.

## Controlling it from outside

A few MQTT topics let you control voice without touching the device. See [MQTT](MQTT#voice-if-enabled) for the topic shapes:

- `voice/trigger`: start a listen turn programmatically (skip the wake word).
- `voice/mute_set`: `ON` mutes everything (wake detector stops, mic stays closed).
- `voice/mute`: published when mute state changes.
- `voice/status`: published when the assistant state changes (ready / muted / listening / answering).

Useful pattern: bind a physical button to publish to `voice/trigger` so the front buttons act as a push-to-talk.

## Quirks worth knowing

- **The wake detector skips the first 100 mel frames after startup.** The TFLite LSTM state would otherwise be cold and produce false positives. You'll notice a brief "warm up" period.
- **The TFLite interpreter is rebuilt on every detector start.** Resetting variable tensors in the converted streaming graphs isn't reliable, so a full rebuild is the workaround.
- **The score window zeros after a confirmed detection.** Otherwise the same high-confidence cluster would trigger repeatedly within the cooldown.
- **Wake detection restarts 1.5s after the session ends.** This avoids the assistant re-triggering on its own TTS output.
- **GitHub rate limit:** the model list fetch is unauthenticated, so 60 refreshes per hour from your IP and you'll start getting empty lists for a while.

## "It's not detecting my wake word"

Walk through these in order:

1. Is the wake-word toggle on, and is `voiceWakeModelName` actually pointing at a model file that exists? The settings screen tells you the model status: "Loaded", "File not found", or "Load error".
2. Is the VAD model present? If you see "VAD model not present" in logs, the detector is unfettered but slightly less reliable. Re-enable wake-word detection to retry the auto-download.
3. Turn on the score bar and watch the live score. If your hotword pushes it above the threshold but not by much, raise sensitivity slowly.
4. Cooldown can mask repeated tests. Drop `voiceWakeCooldownSec` to 1 while you're tuning.
5. Try a known-good model from the official ESPHome list (`okay_nabu`, `hey_jarvis`) to confirm the detection chain itself is fine.

Going deeper: [Troubleshooting](Troubleshooting) has the catch-all problems.
