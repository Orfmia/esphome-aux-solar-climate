# ESPHome AUX Air Conditioner + Solar Surplus for Home Assistant

🇬🇧 English · [🇮🇹 Italiano](README.it.md)

Control an **AUX split air conditioner** [or other compatible ones](docs/COMPATIBILITA.md) from Home Assistant with an ESP32 and ESPHome, and run it
**on your photovoltaic surplus**: the air conditioner starts when the panels export enough power,
modulates its power limit to follow the surplus, and stops when the surplus disappears or a window is open.

The project does not interfere with the normal operation of the air conditioner; instead, it intervenes to make use of surplus electrical energy when the air conditioner is switched off.

> ⚠️ **Disclaimer.** This is a hobby project shared as-is, with no warranty. You connect a DIY board
> to the service port of your air conditioner: you do it at your own risk and it may void the warranty.
> Only low voltage (12 V) is involved, but never work on the mains side. See the [license](LICENSE).

## What you get

- **ESPHome firmware** exposing the whole AUX protocol to Home Assistant (climate entity, fan, swing, presets,
  indoor/outdoor/refrigerant/compressor temperatures, defrost state, inverter power, louvers, LED display)
  plus a **power limit slider** (30–100 %). Based on the excellent
  [GrKoR/esphome_aux_ac_component](https://github.com/GrKoR/esphome_aux_ac_component).
- **4 Home Assistant automations** that make the air conditioner follow the solar surplus:

  | # | Automation | Job |
  |---|------------|-----|
  | 01 | Safety net & manual reset | Restores power to 100 % when leaving automatic mode, at HA restart, at sunset, or on manual start |
  | 02 | Unified management with hysteresis | Start (≥ 400 W for 15 min), modulation of the power limit, stop (< 100 W) |
  | 03 | Open windows warning | Notifies when conditions are good but windows are open |
  | 04 | Enable/disable sync | Enables or disables automation 02 from one selector (`On / Estate / Inverno / Off`) |

- A **notification script** (phones + text-to-speech on a smart speaker).
- A ready-made **dashboard overview** that explains in plain words why the air conditioner is on, waiting or off
  (surplus, windows, outdoor temperature, ramp), with diagnostics and history graphs.
- **Hardware guide** and a redrawn [wiring diagram](docs/images/wiring.svg).

## How it works in one minute

```
PV panels ─► PZEM + ESP32 ─► MQTT ─► sensor.ritorno_alla_rete_potenza (W, + export / − import)
                                      ├─► min over 15 min  ─► decides START   (≥ 400 W)
                                      └─► mean over 5 min  ─► modulates / STOPS (< 100 W)

Outdoor temp (weather station, fallback: forecast) ─► Summer: cool ≥ 27.5 °C · Winter: heat 7…17 °C
Windows group open > 1 min ─► stop / do not start

Home Assistant ─► ESPHome (ESP32) ─► UART 4800 8E1 ─► AUX air conditioner
```

Details: [docs/how-it-works.md](docs/how-it-works.md).

## Repository layout
<img src="docs/images/logica_AUX-UK.jpeg" alt="Descrizione">
```
esphome/                 ESPHome YAML + secrets.yaml.example
homeassistant/
  automations/           01…04 Clima Auto automations
  scripts/               notification script (example)
  helpers/               MQTT sensor, statistics sensors, input helpers, window group
  dashboard/             "Clima Auto" overview dashboard (manual card, paste into a dashboard)
docs/
  hardware.md            parts list, wiring, flashing
  home-assistant.md      helpers, entities to adapt, installation order
  how-it-works.md        logic, formulas, tuning guide
  troubleshooting.md     common problems
  images/wiring.svg      wiring diagram
```

(Every document also exists in Italian: `*.it.md`.)

## Quick start

1. **Build the interface** → [docs/hardware.md](docs/hardware.md) (ESP32 DevKit + buck converter + level shifter).
2. **Flash ESPHome**: copy `esphome/secrets.yaml.example` to `secrets.yaml`, fill it in, then install
   `esphome/condizionatore.yaml` (first flash over USB, then OTA). Adopt the device in Home Assistant.
3. **Create the helpers, sensors and group** → [homeassistant/helpers](homeassistant/helpers) and
   [docs/home-assistant.md](docs/home-assistant.md).
4. **Create the notification script** → [homeassistant/scripts](homeassistant/scripts) (adapt names).
5. **Import the four automations** → [homeassistant/automations](homeassistant/automations)
   (keep the aliases, automation 04 depends on automation 02's entity id).
6. **Adapt the entity ids** and the **power values to your air conditioner** (`potenza_max_clima`, thresholds):
   see [Tuning](docs/how-it-works.md#tuning-for-your-air-conditioner).
7. Set `Attivazione Clima Automatico` to `On`, `Estate` or `Inverno`.
8. *(Optional)* Add the [overview dashboard](homeassistant/dashboard/clima_auto_overview.yaml)
   (see [docs/home-assistant.md](docs/home-assistant.md#9-overview-dashboard-optional)).

## Requirements

- Home Assistant (recent release, "triggers/actions" YAML syntax) and the ESPHome integration (ESPHome ≥ 2026.4.0)
- An AUX air conditioner supported by `aux_ac` – see the
  [upstream compatibility list](https://github.com/GrKoR/esphome_aux_ac_component)
- A measurement of your **grid export power** (any source, see [docs/home-assistant.md](docs/home-assistant.md))
- Optional: outdoor temperature sensor, window/door sensors, a smart speaker, the Companion app for notifications

## Tested with

- AUX **ASW-H12C5A4/CAR3DI-EU** (12 000 BTU, 3.5 kW cooling, 1.10 kW heating / 1.18 kW cooling input) – a close
  relative of the `ASW-H12C5A4/CAR3DI-B8-5` listed upstream.
- ESP32 DevKit WROOM-32 with ESPHome (esp-idf framework).

Other AUX models may work: check the upstream list and share your results via an issue or a pull request.

## Credits

- [GrKoR/esphome_aux_ac_component](https://github.com/GrKoR/esphome_aux_ac_component) – the ESPHome component
  that does all the protocol work. This project only configures and uses it.
- The ESPHome and Home Assistant communities.

## License

[GPL-3.0](LICENSE)
