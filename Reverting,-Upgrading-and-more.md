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
- **Screen Saver**: Enable or Disable Screensavers.
- **Screen Saver Delay**: Set the delay after which the screensaver should start if no touch is detected.
- **Screen Saver Type**: Select one from multiple screensavers.
- **HTTP Server**: Shows the status of the HTTP Server used for interacting with the device. If it didnt start you can start it from here.
- **Lite Mode**: Only start the HTTP server and not the webview. This can be used if you want to use other applications.
- **Back**: Saves every setting and reloads the webview.