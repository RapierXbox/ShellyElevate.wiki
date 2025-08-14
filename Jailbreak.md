# Using Developer Settings and ADB over USB

This guide explains how to enable Developer Settings and ADB, disassemble your device, install necessary apps, and set up the ShellyElevate app.
> [!CAUTION]
> The Developer Settings are not designed for regular consumers. Discovering these settings required deep snooping in the Stargate app. Changing these settings can lead to bricking your device. Follow this guide precisely and **only enable ADB**. Proceed with caution!

> [!CAUTION]
> When powering the disassembled Wall Display with the included PSU, ensure that no live wires are exposed. Contact with grid power can result in severe injury or instant death. Only use this method if you know what you are doing.
## Required Software and Tools

- **Android Platform Tools**:  
  [Download Here](https://developer.android.com/tools/releases/platform-tools)

- **Latest APKs**:  
  Get the newest versions of the **ShellyElevate APK** and the **ultra-small-launcher APK** from the [releases page](https://github.com/RapierXbox/ShellyElevate/releases).

## Enabling Developer Settings and ADB

1. **Access Device Information**  
   Navigate to:  
   **Settings → General → About Device**  
   <br>
   <img src="https://github.com/user-attachments/assets/7edab26f-a479-4fb3-9574-4d4177fc26ea" width="300" alt="About Device">

2. **Activate Developer Settings**  
   On the *About Device* screen, you will see the texts indicating **(H)ardware revision** and **(F)W version**. Tap them in the following order:  
   **F, H, F, F, H, F, H, H**

3. **Enable ADB**  
   Once redirected to the Developer Settings, **enable ADB only**.  
   <br>
   <img src="https://github.com/user-attachments/assets/8ed4c257-b100-4c45-ac91-d37ca61d3dc3" width="300" alt="Developer Settings">

---

## Disassembly

1. **Remove the Backplate**  
   - Unscrew the four screws holding the backplate in place and keep them safe.  
   <br>
   <img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/9e2cd91a-49cb-4e09-ba2c-795ce61a37f5" width="300" alt="Removing Backplate">

2. **Disconnect the FPC Cable**  
   - Carefully lift the backplate and disconnect the FPC cable from the motherboard.  
   <br>
   <img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/e191d87a-7436-48a0-b0da-768f65cfd05b" width="500" alt="Disconnecting FPC Cable">
3. **Remove the daughterboard**
   - Remove the three screws securing the small daughterboard.<br>
   <img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/0c880fed-36c8-47e6-9321-e538faafdd22" height=300><img/>
4. **Prepare the Motherboard**
   - Remove the two highlighted screws.
   - Carefully lift up the microphone and the wifi antenna.
   - Now lift up the whole motherboard a bit to make sure its free. <br/>
   <img src="https://github.com/user-attachments/assets/8d3a47fc-9b20-4113-8209-cd072317c675" width=300><img/>
5. **Power the Motherboard**
   - There are two options to do this:
       1. Using a Bench Top PSU or a chopped USB cable connect these two pins on the daughterboard to 5v and GND: <br/>
           <img src="https://github.com/user-attachments/assets/773a0637-6956-4be0-8d8e-69728411426d" width=250><img/><sub>picture by luka177<sub/>
       2. Using the wall PSU provided with the display:<br/>
           <img src="https://github.com/user-attachments/assets/858e69bd-13b3-4d85-98ed-b47c27034fae" width=250><img/>
   - Connect the FPC back to the Motherboard and wait for it to **fully** boot up.
6. **Connect to USB**
   - Now carefully lift up the motherboard and connect your usb cable. <br/>
   <img src="https://github.com/user-attachments/assets/f2c9e8ba-1090-4929-882c-b82cc8266ab5" width=250><img/>

> [!TIP]
> When assembling the wall display at the end of the guide, make sure to watch out for the rubber piece for the lux sensor and ensure it is in its spot. <br/>

<img src="https://github.com/user-attachments/assets/9915a55f-f3b3-4f31-9a04-864044e064cb" width=200><img/>

## Installing Everything

1. **Connect to Your Wall Display**  
   Run the following command:
   ```bash
   ./adb usb
   ./adb devices -l
   ```

2. **Disable the Shelly App**  
   Execute these commands to disable the Shelly app:
   ```bash
   ./adb root
   ./adb shell pm disable cloud.shelly.stargate
   ```

3. **Install the Apps**  
   - **Ultra-small Launcher:**
     ```bash
     ./adb install ultra-small-launcher.apk
     ```
   - **ShellyElevate App:**
     ```bash
     ./adb install -g ShellyElevateV2.apk
     ./adb shell appops set me.rapierxbox.shellyelevatev2 WRITE_SETTINGS allow
     ```
5. **Enable ADB over TCP** <br/>
   Execute the following commands to enable ADB permanently:
   ```bash
   settings put global development_settings_enabled 1
   settings put global adb_enabled 1
   setprop persist.adb.tcp.port 5555
   setprop service.adb.tcp.port 5555
   stop adbd
   start adbd
   ```
4. **Reboot the Device**  
   Reboot using:
   ```bash
   ./adb shell reboot
   ```
   After the reboot, you should first see the launcher, then after 2-10s a white screen.

## Setting Up the ShellyElevate App  
*This setup is required only once.*

1. **Activate the Hidden Buttons**  
   - Tap the **bottom right** of the display **10 times**.
   - Then, tap the **bottom left** of the display **10 times**.
   - You can also open the settings over adb using: `adb shell am start -n me.rapierxbox.shellyelevatev2/.SettingsActivity`
   <br>
   <img src="https://github.com/user-attachments/assets/d4aabd7e-0bd7-48a0-9560-39342f8197bb" width="200" alt="Hidden Buttons">
   <br>
   <sub>The invisible buttons are highlighted in red in this image.</sub><br/>
   

2. **Access and Reset Settings (if needed)**  
   - You will enter the settings menu.  
   - If you lose count of the taps, press the left button once to reset the counter.
   <br>
   <img src="https://github.com/user-attachments/assets/d24f4cbb-d7df-4740-b5fa-666779adca94" width="200" alt="Reset Counter">

3. **Configure Home Assistant**  
   - Tap the button to automatically retrieve the Home Assistant IP.
   - If automatic detection fails, manually enter the URL in the provided text field.
   - Press the back button to save the settings and load Home Assistant.
4. **Other Settings**
   - You can read what all settings do [here](https://github.com/RapierXbox/ShellyElevate/wiki/Reverting,-Upgrading-and-more#settings) 

> [!TIP]
> Give the wall display a static IP in your router's configuration so it will be easier to connect later on.