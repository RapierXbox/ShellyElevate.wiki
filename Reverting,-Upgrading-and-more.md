# Reverting, Upgrading and more
On this page you will find guides on how to revert to the stock app and more.
### Reverting
- Connect to your Wall Display using:
`./adb connect <ip of your display>`
- Now disable ShellyElevate and enable Stargate
```
./adb shell pm disable me.rapierxbox.shellyelevatev2
./adb shell pm enable cloud.shelly.stargate
```
- Now in the launcher open **Stargate Placeholder**
### Updating
- Download the newest version of ShellyElevateV2
- Now install it using:
```
./adb install -g -r <location of the new apk>
./adb reboot
```
### Settings
You may need to scroll down a bit to see all options:
- **Find HA URL**: Pressing on this button will find the URL of your homeassistant instance.
- **Webview URL**: This will probably the url to your homeassistant instance, though you can also set this to **any** other URL.
- **Switch on Swipe**: This feature switches the relay in the back of the device when you swipe over the display.
- **Automatic Brightness**: Automaticly adjusts the brightness of the display according to your ambient light level.
- **Brightness**: Set the brightness here, when automatic brightness is off.
- **Screen Saver**: Enable or Disable Screensavers.
- **Screen Saver Delay**: Set the delay after which the screensaver should start if no touch is detected.
- **Screen Saver Type**: Select one from multiple screensavers.
- **HTTP Server**: Shows the status of the HTTP Server used for interacting with the device. If it didnt start you can start it from here.
- **Extended JavaScript Interface**: Enable the extended JS interface used for setting device settings.
- **Lite Mode**: Only start the HTTP server and not the webview. This can be used if you want to use other applications.
- **MQTT**: Enable MQTT here.
- **MQTT Broker**: Set the broker address here. (`tcp://you.boker.com`)
- **MQTT Port**: Set the port for the broker here.
- **MQTT Username**: Set the username for the MQTT Login here.
- **MQTT Password**: Set the password for the MQTT Login here.
- **Back**: Saves every setting and reloads the webview.
### Javascript Interface
- `ShellyElevate.getRelay()`: Return the relay state as a `boolean`.
- `ShellyElevate.getLux()`: Return the last lux value as an `int`.
- `ShellyElevate.getTemperature()`: Return the current temperature as a `double`.
- `ShellyElevate.getHumidity()`: Return the current humidity as a `double`.
- `ShellyElevate.getScreenBrightness()`: Return the current screen brightness as an int. (0-255)
- `ShellyElevate.getScreenSaverRunning()`: Returns if the screen saver is currently running as a `boolean`.
- `ShellyElevate.getScreenSaverEnabled()`: Returns if the screen saver option is enabled as a `boolean`.
- `ShellyElevate.getScreenSaverId()`: Returns the current screen saver ID as an `int`.
- `ShellyElevate.getExtendedJavascriptInterfaceEnabled()`: Return if the Extended Javascript Interface is enabled as a `boolean`.
#### Extended Javascript Interface
These functions only work if the option is set in the settings.
- `ShellyElevate.setRelay(boolean state)`: Sets the relay state.
- `ShellyElevate.sleep()`: Starts the screen saver.
- `ShellyElevate.wake()`: Stops the screen saver.
- `ShellyElevate.setScreenBrightness(int brightness)`: Sets the screen brightness. Only works reliably if automatic brightness is off.
- `ShellyElevate.setScreenSaverEnabled(boolean enabled)`: Enables or disables the automatic launching of screen savers.
- `ShellyElevate.setScreenSaverId(int id)`: Sets the screen saver ID.
### Screen Savers
- **Screen Off**: 0
- **Digital Clock**: 1
- **Digital Clock and Date**: 2



