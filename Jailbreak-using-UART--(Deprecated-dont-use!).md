### Using UART
This guide is deprecated use the new one!
#### Required Software and Tools
* a [USB2UART](https://aliexpress.com/item/32694152202.html) Adapter
* a software [PuTTY](https://www.putty.org) for communicating with the USB2UART Adapter
* [Anroid Plattform Tools](https://developer.android.com/tools/releases/platform-tools)
* newest version of the ShellyElevate APK and the ultra-small-launcher APK found in [releases](https://github.com/RapierXbox/ShellyElevate/releases)
* a thin wire preferably some magnet wire
* a soldering iron
* some kind of tape or hotglue
#### Disassembly and Soldering
##### 1. Remove Backplate:
* Remove the four screws holding the backplate in place and store them safely.<br>
<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/9e2cd91a-49cb-4e09-ba2c-795ce61a37f5" width=350><img/>
* Lift the backplate cautiously and disconnect the FPC cable from the motherboard.<br>
<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/e191d87a-7436-48a0-b0da-768f65cfd05b" width=550><img/>
##### 2. Remove Daughterboard:
* Remove the three screws securing the small daughterboard.<br>
<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/0c880fed-36c8-47e6-9321-e538faafdd22" width=350><img/>
##### 3. Soldering:
* Prepare your soldering iron and two small wires.
* Solder the wires to the rx and tx pads.
* Secure the wires with tape or hot glue to prevent accidentally ripping out the pads.
* Your setup should look like this this:<br>
<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/df5491c8-02c4-4b11-9984-849048d78136" width=300><img/>
##### 4. Reconnect Power and Connect Adapter
* Connect power to the daughterboard and connect it to the motherboard<br>
<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/948a7e51-815b-4deb-8b2d-58e2f3c88134" width=300><img/><sub>picture by luka177<sub/>
* Connect the UART-to-USB adapter. Your setup should look like this:<br>
<img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/af3a176d-3b8d-4a5e-9afe-1b01265e4920" width=400><img/>
(**NOTE:** I accidentally switched up 3v3 and rx in this picture but you should get the idea.)
#### Installing everything
##### 1. Connect to UART Adapter:
* Connect to your UART adapter using PuTTY at 921600bps.
##### 2. Get root access:
* In the shell, type `su` to get root access.
##### 3. Enable ADB:
* Execute the following commands to enable ADB permanently: <br>
`settings put global development_settings_enabled 1` <br>
`settings put global adb_enabled 1`<br>
`setprop persist.adb.tcp.port 5555`<br>
`setprop service.adb.tcp.port 5555`<br>
`stop adbd`<br>
`start adbd`<br>
##### 4. Get IP Address:
* Obtain your IP address by typing `ifconfig`.
##### 5. Connect via ADB:
* On your computer, navigate to the platform tools directory and connect using: `./adb connect <your ip>:5555`
##### 6. Disable Shelly App:
* Disable the Shelly app with: `./adb root` <br>
`./adb shell pm disable cloud.shelly.stargate`<br>
##### 7. Install Launchers and Apps:
* Install the ultra-small launcher: `./adb install ultra-small-launcher.apk`
* Install the ShellyElevate app: <br>
`./adb install -g ShellyElevateV2.apk`<br>
* If you have previously installed ShellyElevate and want to update it, download the newest release and add the `-r` flag when installing. 
##### 8. Reboot and Launch
* Reboot the device with: `./adb shell reboot`
* After rebooting you are going to be met with a white screen!
##### 9. Setting up the Shelly Elevate app <sub>you should only have to do this one time<sub/>
* Click the bottom right of the display 10 times <br>
* After that click the bottom left of the display 10 times <br>
<img src="https://github.com/user-attachments/assets/d4aabd7e-0bd7-48a0-9560-39342f8197bb" width=200><img/><sub>the invisible buttons are highlightet red in this image<sub/>
* You now will be in the settings. If you lost track of the times you pressed the right button just press the left button once to reset the count. <br>
<img src="https://github.com/user-attachments/assets/d24f4cbb-d7df-4740-b5fa-666779adca94" width=200><img/>
* Now press on the Button to automaticly get the Home Assistant IP <br>
* If that doesnt work for you enter it in the text field below <br>
* Press back to save and load Home Assistant <br>