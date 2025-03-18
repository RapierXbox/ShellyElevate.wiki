## Endpoints

### Root Endpoint

- **URL:** `/`
- **Method:** `GET`
- **Description:** Returns a welcome message.
- **Response Example:**

  ```json
  {
    "message": "ShellyElevateV2 by RapierXbox"
  }
  ```

---

### Settings Endpoint

#### GET /settings

- **URL:** `/settings`
- **Method:** `GET`
- **Description:** Retrieves all current application settings. You can use this to see all configurable values over POST.
- **Response Example:**

  ```json
  {
    "success": true,
    "settings": {
      "homeAssistantIp": "192.168.1.123",
      "switchOnSwipe": true,
      "screenSaver": true,
      "automaticBrightness": true
    }
  }
  ```

#### POST /settings

- **URL:** `/settings`
- **Method:** `POST`
- **Description:** Updates the application settings. Expects a JSON body with key-value pairs.
- **Request Example:**

  ```json
  {
    "screenSaver": false,
    "automaticBrightness": false
  }
  ```

- **Response Example:**

  ```json
  {
    "success": true,
    "settings": {
      "homeAssistantIp": "192.168.1.123",
      "switchOnSwipe": true,
      "screenSaver": true,
      "automaticBrightness": true
    }
  }
  ```

---

### Media Endpoints

All media endpoints are prefixed with `/media/`.
When playing a file as music it loops and gets paused while a non music file gets played.

#### POST /media/play

- **URL:** `/media/play`
- **Method:** `POST`
- **Description:** Initiates playback of a media file.
- **Expected JSON Parameters:**
  - `url` (string): URL of the media file.
  - `music` (boolean): `true` for music playback; `false` for sound effects.
  - `volume` (double): Volume level to set (0 - 1).
- **Request Example:**

  ```json
  {
    "url": "http://example.com/media.mp3",
    "music": true,
    "volume": 0.75
  }
  ```

- **Response Example:**

  ```json
  {
    "success": true,
    "url": "http://example.com/media.mp3",
    "music": true,
    "volume": 0.75
  }
  ```

#### POST /media/pause

- **URL:** `/media/pause`
- **Method:** `POST`
- **Description:** Pauses the currently playing music.
- **Response Example:**

  ```json
  {
    "success": true
  }
  ```

#### POST /media/resume

- **URL:** `/media/resume`
- **Method:** `POST`
- **Description:** Resumes paused music playback.
- **Response Example:**

  ```json
  {
    "success": true
  }
  ```

#### POST /media/stop

- **URL:** `/media/stop`
- **Method:** `POST`
- **Description:** Stops all media playback that also includes non music files.
- **Response Example:**

  ```json
  {
    "success": true
  }
  ```

#### GET/POST /media/volume

- **URL:** `/media/volume`
- **Methods:** `GET`, `POST`
- **Description:** 
  - **GET:** Retrieves the current volume level.
  - **POST:** Sets a new volume level. Expects a JSON body with the `volume` parameter.
- **POST Request Example:**

  ```json
  {
    "volume": 0.5
  }
  ```

- **Response Example (GET/POST):**

  ```json
  {
    "success": true,
    "volume": 0.5
  }
  ```

---

### Device Endpoints

All device endpoints are prefixed with `/device/`.

#### GET/POST /device/relay

- **URL:** `/device/relay`
- **Methods:** `GET`, `POST`
- **Description:**
  - **GET:** Returns the current state of the relay.
  - **POST:** Updates the relay state. Expects a JSON body with the `state` parameter.
- **GET/POST Response Example:**

  ```json
  {
    "success": true,
    "state": true
  }
  ```

- **POST Request Example:**

  ```
  {
    "state": true
  }
  ```

#### GET /device/getTemperature

- **URL:** `/device/getTemperature`
- **Method:** `GET`
- **Description:** Retrieves the current temperature reading.
- **Response Example:**

  ```json
  {
    "success": true,
    "temperature": 25.3
  }
  ```

#### GET /device/getHumidity

- **URL:** `/device/getHumidity`
- **Method:** `GET`
- **Description:** Retrieves the current humidity reading.
- **Response Example:**

  ```json
  {
    "success": true,
    "humidity": 45.0
  }
  ```

#### GET /device/getLux

- **URL:** `/device/getLux`
- **Method:** `GET`
- **Description:** Retrieves the current lux (light) sensor reading.
- **Response Example:**

  ```json
  {
    "success": true,
    "lux": 120.5
  }
  ```
#### POST /device/sleep

- **URL:** `/device/sleep`
- **Method:** `POST`
- **Description:** Starts the screen saver.
- **Response Example:**

  ```json
  {
    "success": true,
  }
  ```
#### POST /device/wake

- **URL:** `/device/wake`
- **Method:** `POST`
- **Description:** Stops the screen saver.
- **Response Example:**

  ```json
  {
    "success": true,
  }
  ```
#### POST /device/reboot

- **URL:** `/device/reboot`
- **Method:** `POST`
- **Description:** Reboots the device. You can only do this 20s after the application is started, to prevent bricking your device.


---

### Webview Endpoints

All device endpoints are prefixed with `/webview/`.

#### POST /webview/refresh

- **URL:** `/webview/refresh`
- **Method:** `POST`
- **Description:** Refreshes the webview page.
- **Response Example:**

  ```json
  {
    "success": true,
  }
  ```

#### POST /webview/inject

- **URL:** `/webview/inject`
- **Method:** `POST`
- **Description:** Injects automaticly run JavaScript into the currently displayed website.
- **POST Request Example:**

  ```json
  {
    "javascript": "alert(\"Good Morning!\")"
  }
  ```

- **Response Example:**

  ```json
  {
    "success": true,
  }
  ```

---

## Error Handling

For unsupported URIs or HTTP methods, the API returns a JSON error response. Common error responses include:

- **Invalid Request Method:**

  ```json
  {
    "success": false,
    "error": "Invalid request method"
  }
  ```

- **Invalid Request URI:**

  ```json
  {
    "success": false,
    "error": "Invalid request URI"
  }
  ```