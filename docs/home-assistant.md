# Home Assistant setup

🇬🇧 English · [🇮🇹 Italiano](home-assistant.it.md)

## 1. Installation order

1. ESPHome device adopted in HA (see [hardware guide](hardware.md)).
2. [Surplus sensor](#2-the-surplus-sensor) → `sensor.ritorno_alla_rete_potenza`
3. [Statistics sensors](#3-statistics-sensors)
4. [Input helpers](#4-input-helpers) (selector + memory of the power limit)
5. [Window group](#5-window-group)
6. [Notification script](#6-notification-script)
7. [Automations](#7-automations) 01 → 04
8. [Adapt the entity ids](#8-entities-to-adapt)

## 2. The surplus sensor

The whole system is driven by a single number: the power exported to the grid, in watts.

| Value | Meaning |
|-------|---------|
| positive | PV surplus exported to the grid |
| negative | power imported from the grid (production is not enough) |

In the reference installation it is computed by an **ESP32 reading a PZEM power meter** and published over **MQTT**
(`homeassistant/helpers/mqtt_surplus_sensor.yaml`). The firmware of that meter is not part of this repository:
any source works as long as the entity `sensor.ritorno_alla_rete_potenza` follows the sign convention above.

Alternative with a template sensor from an existing bidirectional grid meter
(here `sensor.grid_power` is positive when **importing**, so it is negated):

```yaml
template:
  - sensor:
      - name: "Ritorno alla Rete Potenza"
        unique_id: ritorno_alla_rete_potenza
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        state: "{{ -(states('sensor.grid_power') | float(0)) }}"
```

Adapt the formula if your meter uses the opposite sign, or if you want to compute the surplus as
`production − house consumption`.

## 3. Statistics sensors

`homeassistant/helpers/statistics_sensors.yaml` creates:

| Entity | Characteristic | Window | Used for |
|--------|----------------|--------|----------|
| `sensor.ritorno_rete_potenza_minima_15m` | minimum | 15 min | **start** decision (stable surplus) |
| `sensor.ritorno_rete_potenza_media_5m` | mean | 5 min | **modulation** and **stop** |

They can also be created from *Settings → Devices & services → Helpers → Statistics*, with the same
characteristic and *max age*. The resulting entity ids must match the table.

## 4. Input helpers

`homeassistant/helpers/input_helpers.yaml`:

- `input_select.attivazione_clima_automatico` – options **`On`, `Estate`, `Inverno`, `Off`**
  (quote them in YAML, unquoted `On`/`Off` become booleans).
  - `On`: cooling and heating, chosen by outdoor temperature
  - `Estate`: cooling only · `Inverno`: heating only
  - `Off`: automatic management disabled
- `input_number.limite_potenza_clima_memoria` – 30…100 %, remembers the last power limit sent to the unit
  (the ESPHome number is write-only from the automation's point of view).

## 5. Window group

`homeassistant/helpers/window_group.yaml` creates `binary_sensor.finestre_casa`, **on** when *any* member is open.
Replace the members with your own sensors. No window sensors? Create the group with a single dummy member or
remove the window logic from the automations.

## 6. Notification script

`homeassistant/scripts/messaggistica_condizionata.yaml` exposes `script.messaggistica_condizionata` with the fields
`titolo`, `messaggio` and `abilita_tts`.

In the example, four switches (`switch.notify_phone_*`) enable push notifications to four phones through the Companion
app (`notify.mobile_app_phone_*`), while `abilita_tts` also speaks the message on a smart speaker
(`tts.google_say` on `media_player.cucina`). **All names are placeholders**: replace them, remove the phones you do not
need, or keep a single `notify` call. The automations only depend on the script name and its three fields.

## 7. Automations

Create each file as a new automation (*Settings → Automations → Create → Edit in YAML*) or place them in your
`automations.yaml`.

| File | Alias |
|------|-------|
| `01_paracadute_reset_manuale.yaml` | Clima Auto: 01 - Paracadute e Reset Manuale |
| `02_gestione_unificata_isteresi.yaml` | Clima Auto: 02 - Gestione Unificata con Isteresi (400W/100W) |
| `03_avviso_finestre_aperte.yaml` | Clima Auto: 03 - Avviso Finestre Aperte |
| `04_sincronizzazione_abilitazione.yaml` | Clima Auto: 04 - Sincronizzazione Abilitazione Automazione |

> Automation 04 turns automation 02 on/off by entity id:
> `automation.clima_auto_02_gestione_unificata_con_isteresi_400w_100w`.
> Home Assistant builds that id from the alias, so **do not rename automation 02**, or update automation 04.

## 8. Entities to adapt

Open *Developer tools → States* and search the real ids on your system.

| Entity in the files | What it is | Where it is used |
|---------------------|------------|------------------|
| `climate.esphome_condizionatore_climatizzatore_aux` | Climate entity of the ESPHome device | 01, 02, 03 |
| `number.area_tecnica_esphome_condizionatore_ac_limite_potenza` | "AC Limite Potenza" slider. The `area_tecnica_` prefix comes from the area/device naming of the reference installation: **yours will likely be different** | 01, 02 |
| `input_select.attivazione_clima_automatico` | Mode selector | 01, 02, 03, 04 |
| `input_number.limite_potenza_clima_memoria` | Power limit memory | 01, 02 |
| `sensor.ritorno_alla_rete_potenza` | Surplus (source) | statistics |
| `sensor.ritorno_rete_potenza_minima_15m` / `_media_5m` | Statistics | 02, 03 |
| `binary_sensor.finestre_casa` | Windows group | 02, 03 |
| `sensor.meteo_temperature_l3` | **Outdoor temperature** from a small weather station | 02, 03 |
| `weather.forecast_home` | Weather forecast, used as **fallback** for the outdoor temperature | 02, 03 |
| `script.messaggistica_condizionata` | Notifications | 02, 03 |
| `sun.sun` | Sun position (built in) | 02 |

### Outdoor temperature and fallback

Automations 02 and 03 read the outdoor temperature from `sensor.meteo_temperature_l3`. If that sensor is
`unknown`, `unavailable`, `none` or empty, they fall back to the `temperature` attribute of `weather.forecast_home`.
If that is missing too, the value becomes **0 °C**, which means "no valid mode": a running air conditioner is
switched off and none is started. If you have no weather station, point the first entity to any outdoor temperature
sensor – for instance the *AC Temp Esterna* entity exposed by the ESPHome device (it is only updated while the
unit is powered) – or simply rely on the forecast.

## 9. Overview dashboard (optional)

`homeassistant/dashboard/clima_auto_overview.yaml` is a single *vertical stack* card with:


|   |   |
|-----------------|-------|
| *Analysis and diagnosis** – a markdown card that reads the same inputs as the automations and states, in plain words, *why* the air conditioner is in its current state: `Off`, night pause, open windows (and which ones),  critical surplus, waiting for a stable surplus, waiting for the right outdoor temperature, too cold for heating,  soft-start ramp, running normally, or ready to start. The climate thermostat card and a window-history timeline |  <img src="images/D1.png"> |
| **Clima Auto management**: mode selector, windows, stored power limit, inverter power, minimum/mean surplus |  <img src="images/D2.png"> |
| **Air conditioner diagnostics**: compressor, outdoor and refrigerant temperatures, inverter power, fan speed,  defrost, Wi-Fi signal, louvers, uptime |  <img src="images/D3.png"> |
|history graphs: instantaneous / 5-min mean / 15-min minimum surplus against inverter power and power limit|<img src="images/D4.png">|


To use it: *Edit dashboard → Add card → Manual*, paste the file, then replace the entity ids with yours
(see [entities to adapt](#8-entities-to-adapt)). The `sensor.area_tecnica_esphome_condizionatore_ac_*` ids depend on
the area/device naming of the reference installation.

> The diagnosis card repeats the thresholds of automation 02 (400 W, 100 W, 27.5 °C, 17 °C, 7 °C, setpoints
> 25 °C / 31 °C). If you change them in the automation, change them in the card too.
