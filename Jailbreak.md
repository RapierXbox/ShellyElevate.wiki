# Jailbreak (UART / MTKClient)

> [!CAUTION]
> This route involves opening your device and, in the UART case, soldering. There is a real chance of bricking. If you're not comfortable with a soldering iron, stop and consider whether the standard [Installation](Installation) path (enabling Android developer mode via the tap sequence) applies to your model first.

The standard install relies on enabling Android's hidden developer mode via a tap sequence on the About screen. On the original Shelly Wall Display (Stargate, SAWD-0A1XX10EU1) that path doesn't exist, and on a few other early units it has been locked down. You need to get a root shell on the device through a different route, enable ADB from there, and then install ShellyElevate normally.

There are two methods. Pick one:

- **UART**: solder two wires to a debug header on the daughterboard, connect a USB-to-UART adapter, drop into a root shell. Nearly 100% reliable.
- **MTKClient**: software-only flashing approach using the MediaTek bootrom. No soldering, but it doesn't work for everyone. (TODO: write up the working procedure.)

This page covers the UART path in full. Once you have ADB running, you continue with the normal install steps.

## What you'll need

For the UART method:

- A USB-to-UART adapter that supports 3.3V logic. The cheap ones on AliExpress work fine, e.g. [this one](https://aliexpress.com/item/32694152202.html).
- A soldering iron, solder, two short pieces of wire.
- A terminal that can do 921600 baud serial. [PuTTY](https://www.putty.org) on Windows, `screen` or `minicom` on Linux/macOS.
- [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) so you have `adb` on your computer.
- The latest ShellyElevate APK from [Releases](https://github.com/RapierXbox/ShellyElevate/releases) and the [Ultra Small Launcher APK](https://blakadder.com/assets/files/ultra-small-launcher.apk).

## 1. Open the device

Set the display face-down on a soft surface. Remove the four screws holding the backplate and keep them somewhere you won't lose them.

<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/9e2cd91a-49cb-4e09-ba2c-795ce61a37f5" width="350">

Lift the backplate carefully. There's an FPC ribbon cable connecting it to the motherboard. Pop the latch and disconnect it before lifting any further.

<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/e191d87a-7436-48a0-b0da-768f65cfd05b" width="550">

## 2. Remove the daughterboard

The smaller board (the daughterboard with the relays on it) is held in by three screws. Remove them and lift the board out enough that you can reach the back side.

<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/0c880fed-36c8-47e6-9321-e538faafdd22" width="350">

## 3. Solder the UART wires

You're soldering two wires to the daughterboard's debug pads: TX and RX. (You'll get 3.3V and ground from the motherboard side or the adapter; depends on your setup.) Two small wires, tinned, lightly tacked on with a clean iron tip is all you need.

<sub>The voice of experience: rip two wall displays before you get the hang of it.</sub>

Your setup should look something like this:

<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/df5491c8-02c4-4b11-9984-849048d78136" width="300">

## 4. Reconnect power, plug in the adapter

Reconnect the daughterboard to the motherboard (FPC + power) and connect your UART-to-USB adapter to the wires you soldered.

<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/948a7e51-815b-4deb-8b2d-58e2f3c88134" width="300">

<sub>(photo by luka177)</sub>

End result:

<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/af3a176d-3b8d-4a5e-9afe-1b01265e4920" width="400">

(In this picture the 3.3V and RX wires are swapped by accident, but you get the idea.)

## 5. Get a serial console

Open PuTTY (or screen/minicom). Configure:

- The COM port your adapter shows up as
- Speed **921600 baud**
- 8 data bits, no parity, 1 stop bit, no flow control

Open the connection. If the display is already powered, you should see kernel/init output scrolling. Hit Enter and you'll land at a shell prompt.

## 6. Get root and enable ADB

Type `su` to switch to root. Then run these in order to enable ADB over the network and have it survive a reboot:

```sh
settings put global development_settings_enabled 1
settings put global adb_enabled 1
setprop persist.adb.tcp.port 5555
setprop service.adb.tcp.port 5555
stop adbd
start adbd
```

ADB is now listening on port 5555 over Wi-Fi.

## 7. Find the device's IP and connect with ADB

In the same serial shell:

```sh
ifconfig
```

Look for the `wlan0` (or similar) interface and note its IP.

On your computer, from the platform-tools folder:

```bash
adb connect <your-ip>:5555
adb root
```

You're now connected. The serial connection is no longer needed; you can keep it open or close it.

## 8. Disable the stock Shelly app and install the new ones

```bash
adb shell pm disable cloud.shelly.stargate
adb install ultra-small-launcher.apk
adb install Chrome.apk
adb install -g ShellyElevate.apk
```

Order matters less than you'd think, but doing Shelly-disable first means you won't have the stock launcher fighting you for the home button during the rest.

## 9. Reboot

```bash
adb shell reboot
```

After the reboot, the device should come up into Chrome pointing at your Home Assistant. **First boot can take up to a minute** if Wi-Fi takes its time to associate. Don't panic.

From here, jump to [First-Time Setup](First-Time-Setup) to configure the URL and the rest, or [Home Assistant Integration](Home-Assistant-Integration) if you're hooking it into HA.

## Troubleshooting

**Nothing scrolls in PuTTY.**
Wrong baud rate, wrong wires, or your adapter is 5V-only. The Wall Display is 3.3V logic; using a 5V-only adapter without a level shifter can damage the board.

**`su` says permission denied.**
Some early units don't drop you into a root-capable shell. If this is your case, you probably need to look at the MTKClient path or check the community for your specific firmware revision.

**ADB connects but `pm disable` does nothing.**
Make sure you ran `adb root` after `adb connect`. Without it, the disable call silently no-ops.


**The display goes back to the stock Shelly app.**
The launcher selection didn't stick. After your first home press, Android should ask which launcher to use; pick **Ultra Small Launcher** and tick "Always". If you missed the prompt, clear default launcher associations:

```bash
adb shell pm clear-defaults cloud.shelly.stargate
```

Then press home again.

For the broader catch-all problems once you're past the jailbreak, see [Troubleshooting](Troubleshooting).

## MTKClient (TODO)

This method uses the MediaTek bootrom and a tool called [MTKClient](https://github.com/bkerler/mtkclient). No soldering required: you put the SoC into BROM mode (usually by shorting two test points on the back of the board) and then flash from a computer. It works for some people and not others, and the procedure differs slightly between firmware revisions, so I'd rather not write up something half-correct yet.

If you've got it working on your unit, a PR documenting the exact steps for your firmware revision would be very welcome.

## Other models

The newer Wall Display models (Wall Display 2, X2, XL, U1, X2i, XLi, D1) generally let you enable developer mode without all this. That's the path the [Installation](Installation) page covers. The jailbreak procedure above is mostly for the original Stargate. If you have one of the newer units and can't get the tap sequence to expose developer mode, file an issue with your model SKU and firmware version so the docs can be updated.
