# ruuvi-nats-bridge

ESPHome receivers for RuuviTag sensors. Two ESP32 per floor listen
passively for the tags' Bluetooth advertisements and publish every reading
to the NATS MQTT gateway of the [lares](https://github.com/alexander-zimmermann/lares)
cluster, which stores it in TimescaleDB.

```
RuuviTag ──BLE──▶ ESP32 (ESPHome) ──MQTT──▶ NATS ──▶ stream RUUVI ──▶ redpanda-connect ──▶ table ruuvi
```

## Topics

| Topic | Payload |
|---|---|
| `ruuvi/<floor>/<room>/<quantity>` | 60 s average as a bare number, not retained |
| `ruuvi/<receiver>/status` | `online` / `offline`, retained |

Quantities: `temperature` (°C), `humidity` (%), `pressure` (hPa),
`battery_voltage` (V), `movement_counter`, `rssi` (dBm). NATS turns
`ruuvi/OG/Badezimmer-Kinder/temperature` into the subject
`ruuvi.OG.Badezimmer-Kinder.temperature`; lares stores the room as
`OG.Badezimmer-Kinder`, the room key its fault definitions use.

## Files

- `ruuvi-<floor>-<n>.yaml`: one file per receiver, two per floor, with one
  `packages` entry per tag it hears (MAC, floor, room). A tag belongs to
  exactly one receiver, the one on its floor that hears it best.
- `receiver.yaml`: Wi-Fi, MQTT and Bluetooth, shared by every receiver.
- `ruuvitag.yaml`: the sensors of one tag, included per tag.
- `secrets.yaml.example`: template for the gitignored `secrets.yaml`.

## Flash a receiver

```sh
uv sync
cp secrets.yaml.example secrets.yaml   # fill in Wi-Fi, MQTT and OTA passwords
uv run esphome run ruuvi-og-1.yaml     # first time over USB: pick the serial port
uv run esphome logs ruuvi-og-1.yaml    # readings and "MQTT connected"
```

The same for every other receiver file. Later flashes go over the air with
`--device <ip>`: the firewall lets the laptop reach TCP 3232 on the
receivers. That rule must allow the return traffic, or the upload times out.
An S3 or C3 board needs its own `board` id in the receiver file.

The MQTT password belongs to the NATS user `ruuvi`, sealed in lares under
`kubernetes/applications/nats/base`. The Wi-Fi is the IoT LAN, where the
broker is reachable as `mqtt.zimmermann.eu.com`.

## Add or move a tag

1. Read the MAC in the Ruuvi Station app (sensor settings).
2. Add or change its `packages` entry: `mac`, `floor`, `room`. For another
   receiver, move the entry to that receiver's file.
3. Flash every receiver file you changed.

A moved tag keeps writing under the old room until it is reflashed.

## No release binaries

Unlike the other bridges, ESPHome compiles `secrets.yaml` into the firmware,
so a published binary would carry the Wi-Fi and MQTT passwords. CI builds
every receiver with placeholder secrets to prove the config compiles; the
firmware that is flashed is built locally.
