To integrate your Shelly Wall Display with Home Assistant, add the following configurations to your `configuration.yaml`. 
#### Relay
```yaml
switch:
  - platform: rest
    name: Relay Shelly Walldisplay
    resource: http://<your ip>:8080/relay
    body_on: "true"
    body_off: "false"
    is_on_template: "{{ value_json.state }}"
    headers:
      Content-Type: application/json
    scan_interval: 10
```
#### Temperature
```yaml
sensor:
  - platform: rest
    name: Temperature Shelly Walldisplay
    resource: http://<your ip>:8080/getTemp
    value_template: "{{ value_json.temperature }}"
    unit_of_measurement: "°C"
    scan_interval: 120
```
#### Humidity
```yaml
- platform: rest
    name: Humidity Shelly Walldisplay
    resource: http://<your ip>:8080/getHumidity
    value_template: "{{ value_json.humidity }}"
    unit_of_measurement: "%"
    scan_interval: 120
```
#### Thermosthat
If you want to use your Walldisplay as a thermosthat add this:
```yaml
climate:
  - platform: generic_thermostat
    name: Thermostat Shelly Wall Display
    heater: switch.relay_shelly_walldisplay
    target_sensor: sensor.temperature_shelly_walldisplay
```
#### Playing Sounds
```yaml
rest_command:
  play_sound:
    url: "http://<your ip>:8080/playSound"
    method: post
    headers:
      Content-Type: "application/json"
    payload: '{"url": "{{mediaUrl}}"}'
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
  service: rest_command.play_sound
  data:
    mediaUrl: https://www.myinstants.com/media/sounds/airport-open.mp3 #Example replace with the link to your mp3 file.

```