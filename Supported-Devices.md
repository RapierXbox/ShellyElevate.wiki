# Supported Devices

ShellyElevate detects which Shelly Wall Display it's running on and picks the right hardware config automatically. You don't pass a model name or pick anything from a list. The app reads the SKU at startup and configures itself.

Below is the full list. The "internal name" column is what shows up in logs and the `/` API endpoint, in case you ever need to match a code reference to a physical model.

| Display | SKU | Internal name | Relays | Buttons | Proximity | Power button |
|---|---|---|---|---|---|---|
| Wall Display | SAWD-0A1XX10EU1 | STARGATE | 1 | 0 | no | no |
| Wall Display 2 | SAWD-1A1XX10EU1 | ATLANTIS | 1 | 0 | yes | no |
| Wall Display X2 | SAWD-2A1XX10EU1 | PEGASUS | 2 | 0 | yes | no |
| Wall Display XL | SAWD-3A1XE10EU2 | BLAKE | 2 | 4 | yes | yes |
| Wall Display U1 | SAWD-4A1XE10US0 | MAVERICK | 1 | 0 | yes | yes |
| Wall Display X2i | SAWD-5A1XX10EU0 | JENNA | 2 | 0 | yes | yes |
| Wall Display XLi | SAWD-6A1XX10EU0 | CALLY | 2 | 4 | yes | yes |
| Wall Display D1 | SAWD-6A0XX0EU0 | DAYNA | 0 | 0 | yes | yes |

All models have one **input** (the wired switch terminal on the back), one **temperature/humidity sensor**, and one **light sensor**. The temperature and humidity readings have a per-model calibration offset baked in. They're not arbitrary, they were measured against reference sensors for each board.

## What "buttons" vs "input" means

A bit confusingly, the Shelly hardware has two different things:

- **Input**: the screw terminal on the back, meant to be wired to a physical light switch. Acts like a momentary switch input.
- **Buttons**: the capacitive/physical buttons on the front bezel (the XL/XLi models have 4 along one edge).

They show up as separate events both in MQTT and in HA discovery. See [MQTT](MQTT) for the topics.

## V1 vs V2 hardware

There are two generations under the hood:

- **V1** (Stargate, Atlantis, Pegasus): older boards. Relays are switched by writing directly to `/sys/devices/platform/leds/{red,green}_enable`.
- **V2** (Blake, Maverick, Jenna, Cally, Dayna): newer boards. Relays go through Android system properties and an init.rc script (`shelly.relay.N.state` plus `ctl.start cloud.shelly.<model>.relay`). The XL and XLi additionally have **inverted** relay logic in hardware, which the firmware accounts for.

You don't normally need to know this, but it matters if something is off and you're checking [Troubleshooting](Troubleshooting).

## Proximity sensor quirks

On most models with proximity, the sensor is exposed through Android's normal `SensorManager` API. On the X2i (Jenna) and a few others, the proximity state actually comes out as keyboard events on `/dev/input/event4`, mapped to `KEY_F5` (near) and `KEY_F6` (far). ShellyElevate handles both transparently. If proximity isn't working, [Hardware Reference](Hardware-Reference#proximity) has the details.

## What about "coming soon"?

The Wall Display U1 and Wall Display XLi were originally listed as "coming soon" in the old README. They're supported now, as Maverick and Cally in the table above.
