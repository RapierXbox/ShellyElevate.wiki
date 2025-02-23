## Endpoints

### `GET /relay`
Retrieve the current state of the relay.

#### Response
- **200 OK** (application/json)
  ```json
  {
    "state": true
  }
  ```

### `POST /relay`
Set the state of the relay.

#### Request Body
- **postData**: `true` or `false` (boolean as string)

#### Response
- **200 OK** (application/json)
  ```json
  {
    "state": true
  }
  ```
- **400 BAD REQUEST** (application/json)
  ```json
  {"error":"Missing 'enable' header."}
  ```

### `GET /getTemp`
Retrieve the current temperature reading.

#### Response
- **200 OK** (application/json)
  ```json
  {
    "temperature": 23.5
  }
  ```

### `GET /getHumidity`
Retrieve the current humidity level.

#### Response
- **200 OK** (application/json)
  ```json
  {
    "humidity": 55.3
  }
  ```
### `GET /getLux`
Retrieve the current light level in lux.

#### Response
- **200 OK** (application/json)
  ```json
  {
    "lux": 40
  }
  ```

### `POST /playSound`
Play an audio file from a given URL.

#### Request Body
- **postData** (JSON)
  ```json
  {
    "url": "https://example.com/audio.mp3"
  }
  ```

#### Response
- **200 OK** (application/json)
  ```json
  {}
  ```
- **400 BAD REQUEST** (text/plain)
  ```
  Missing 'url' field
  ```

### Default Endpoint
#### Response
- **200 OK** (application/json)
  ```json
  {
    "message": "ShellyElevate by RapierXbox"
  }
  ```

