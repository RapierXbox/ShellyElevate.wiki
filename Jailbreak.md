### Using Developer Settings and ADB
#### Required Software and Tools
* [Anroid Plattform Tools](https://developer.android.com/tools/releases/platform-tools)
* newest version of the ShellyElevate APK and the ultra-small-launcher APK found in [releases](https://github.com/RapierXbox/ShellyElevate/releases)
> [!CAUTION]
> The Developer Settings are not made for normal consumers. I had to do some deep snooping in the Stargate app to find out how to access it. Changing settings in there can lead to bricking your device. As long as you follow this tutorial and just enable ADB there shouldn't be any danger. Proceed with caution!

#### Enabling Developer Settings and ADB:
* Go to **Settings** -> **General** -> **About Device** <br>
<img src="https://github.com/user-attachments/assets/7edab26f-a479-4fb3-9574-4d4177fc26ea" width=350><img/>
* You should see the texts (**H**)ardware revision and (**F**)W version. You are going to press them in this order: F,H,F,F,H,F,H,H<br>
* You should now be redirected to the developer settings. In here **only!!** enable ABD <br>
<img src="https://github.com/user-attachments/assets/8ed4c257-b100-4c45-ac91-d37ca61d3dc3" width=350><img/>
* Now scroll down a bit and click on system information
# A small window should pop up, scroll down to `persist.adb.tcp.port` and `service.adb.tcp.port`, now take note of the port(s).
#### Installing everything
* Connect to your wall display using: <br/>
`./adb connect <your ip>:<your port>`<sub>you can find the ip in the network settings<sub/><br/>
* Disable the Shelly app with:<br>
`./adb root` <br>
`./adb shell pm disable cloud.shelly.stargate`<br>
* Install the ultra-small launcher: `./adb install ultra-small-launcher.apk`
* Install the ShellyElevate app: <br>
`./adb install -g ShellyElevateV2.apk`<br>
* If you have previously installed ShellyElevate and want to update it, download the newest release and add the `-r` flag when installing. 
* Reboot the device with: `./adb shell reboot`
* After rebooting you are going to be met with a white screen!

#### Setting up the Shelly Elevate app <sub>you should only have to do this one time<sub/>
* Click the bottom right of the display 10 times <br>
* After that click the bottom left of the display 10 times <br>
<img src="https://github.com/user-attachments/assets/d4aabd7e-0bd7-48a0-9560-39342f8197bb" width=200><img/><sub>the invisible buttons are highlightet red in this image<sub/>
* You now will be in the settings. If you lost track of the times you pressed the right button just press the left button once to reset the count. <br>
<img src="https://github.com/user-attachments/assets/d24f4cbb-d7df-4740-b5fa-666779adca94" width=200><img/>
* Now press on the Button to automaticly get the Home Assistant IP <br>
* If that doesnt work for you enter it in the text field below <br>
* Press back to save and load Home Assistant <br>