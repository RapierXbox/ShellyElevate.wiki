# Using Developer Settings and ADB over USB

This guide explains how to enable Developer Settings and ADB, disassemble your device, install necessary apps, and set up the ShellyElevate app.
> [!CAUTION]
> The Developer Settings are not designed for regular consumers. Discovering these settings required deep snooping in the Stargate app. Changing these settings can lead to bricking your device. Follow this guide precisely and **only enable ADB**. Proceed with caution!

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
   <img src="https://github.com/user-attachments/assets/7edab26f-a479-4fb3-9574-4d4177fc26ea" width="350" alt="About Device">

2. **Activate Developer Settings**  
   On the *About Device* screen, you will see the texts indicating **(H)ardware revision** and **(F)W version**. Tap them in the following order:  
   **F, H, F, F, H, F, H, H**

3. **Enable ADB**  
   Once redirected to the Developer Settings, **enable ADB only**.  
   <br>
   <img src="https://github.com/user-attachments/assets/8ed4c257-b100-4c45-ac91-d37ca61d3dc3" width="350" alt="Developer Settings">

---

## Disassembly

1. **Remove the Backplate**  
   - Unscrew the four screws holding the backplate in place and keep them safe.  
   <br>
   <img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/9e2cd91a-49cb-4e09-ba2c-795ce61a37f5" width="350" alt="Removing Backplate">

2. **Disconnect the FPC Cable**  
   - Carefully lift the backplate and disconnect the FPC cable from the motherboard.  
   <br>
   <img src="https://github.com/RapierXbox/ShellyElevate/assets/65401386/e191d87a-7436-48a0-b0da-768f65cfd05b" width="550" alt="Disconnecting FPC Cable">

3. **Access the Motherboard**  
   - Remove the screws around the motherboard and lift it up to connect a USB cable.

## Installing Everything

1. **Connect to Your Wall Display**  
   Run the following command:
   ```bash
   ./adb connect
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
   <br>
   <img src="https://github.com/user-attachments/assets/d4aabd7e-0bd7-48a0-9560-39342f8197bb" width="200" alt="Hidden Buttons">
   <br>
   <sub>The invisible buttons are highlighted in red in this image.</sub>

2. **Access and Reset Settings (if needed)**  
   - You will enter the settings menu.  
   - If you lose count of the taps, press the left button once to reset the counter.
   <br>
   <img src="https://github.com/user-attachments/assets/d24f4cbb-d7df-4740-b5fa-666779adca94" width="200" alt="Reset Counter">

3. **Configure Home Assistant**  
   - Tap the button to automatically retrieve the Home Assistant IP.
   - If automatic detection fails, manually enter the URL in the provided text field.
   - Press the back button to save the settings and load Home Assistant.