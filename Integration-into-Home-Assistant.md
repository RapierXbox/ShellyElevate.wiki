To integrate your Shelly Wall Display with Home Assistant, add the following configurations to your `configuration.yaml`. 
#### Relay
```yaml
switch:
  - platform: rest
    name: "Device Relay"
    resource: http://<DEVICE_IP>:8080/device/relay
    method: POST
    body_on: '{"state": true}'
    body_off: '{"state": false}'
    is_on_template: "{{ value_json.state }}"
    headers:
      Content-Type: application/json
```
#### Media Controll
```yaml
rest_command:
  media_play:
    url: http://<DEVICE_IP>:8080/media/play
    method: POST
    content_type: application/json
    payload: '{"url": "{{ url }}", "music": {{ music | default(true) }}, "volume": {{ volume | default(1.0) }}}'

  media_pause:
    url: http://<DEVICE_IP>:8080/media/pause
    method: POST

  media_resume:
    url: http://<DEVICE_IP>:8080/media/resume
    method: POST

  media_stop:
    url: http://<DEVICE_IP>:8080/media/stop
    method: POST

  set_volume:
    url: http://<DEVICE_IP>:8080/media/volume
    method: POST
    content_type: application/json
    payload: '{"volume": {{ volume }}}'

```

#### Temperature
```yaml
sensor:
  - platform: rest
    name: "Device Temperature"
    resource: http://<DEVICE_IP>:8080/device/getTemperature
    method: GET
    value_template: "{{ value_json.temperature }}"
    scan_interval: 10
```
#### Humidity
```yaml
sensor:
  - platform: rest
      name: "Device Humidity"
      resource: http://<DEVICE_IP>:8080/device/getHumidity
      method: GET
      value_template: "{{ value_json.humidity }}"
      scan_interval: 10
```
#### Lux (Light)
```yaml
sensor:
  - platform: rest
    name: "Device Lux"
    resource: http://<DEVICE_IP>:8080/device/getLux
    method: GET
    value_template: "{{ value_json.lux }}"
    scan_interval: 20
```
#### Volume
```yaml
sensor:
  - platform: rest
    name: "Media Volume"
    resource: http://<DEVICE_IP>:8080/media/volume
    method: GET
    value_template: "{{ value_json.volume }}"
    scan_interval: 30
```

#### Thermostat
If you want to use your Walldisplay as a thermostat add this:
```yaml
climate:
  - platform: generic_thermostat
    name: Thermostat Shelly Wall Display
    heater: switch.relay_shelly_walldisplay
    target_sensor: sensor.temperature_shelly_walldisplay
```
#### Dashboard Button to Play Sounds
To add a button to your Home Assistant dashboard, use this YAML in a custom card:
```yaml
show_name: true
show_icon: true
type: button
name: Play Sound
icon: mdi:volume-high
tap_action:
  action: call-service
  service: rest_command.media_play
  data:
    url: https://www.myinstants.com/media/sounds/airport-open.mp3 #Example replace with the link to your mp3 file.

```