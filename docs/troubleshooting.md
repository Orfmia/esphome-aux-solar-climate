# Troubleshooting

🇬🇧 English · [🇮🇹 Italiano](troubleshooting.it.md)

## Hardware / ESPHome

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Device online but the climate entity has no data / does not react | TX and RX not crossed, wrong serial parameters, level shifter wired wrongly | Check the wiring table; the serial must be 4800 8E1; AC TX → GPIO3, GPIO1 → AC RX |
| Cannot flash over USB / upload fails | Signal wires still connected to GPIO1/GPIO3 | Disconnect the two signal wires, flash, reconnect |
| No logs on the serial console | Expected: `logger: baud_rate: 0` | Read logs over Wi-Fi (`esphome logs condizionatore`) |
| ESP32 reboots / unstable | Buck output not 5.0 V, noisy supply | Adjust the buck with a multimeter; add a small LC filter / capacitors on the 5 V rail |
| Buck gives more than 5 V or does not regulate down | A boost module was used | Use a step-down module (MP1584, LM2596, mini-360) |
| Component not found at compile time | The external component could not be downloaded | Check internet access of the ESPHome host; the source is `github.com/GrKoR/esphome_aux_ac_component` |
| Model not working | Not in the supported list | Check the upstream compatibility list and open an issue there |

## Home Assistant

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Automation 02 says an entity is unavailable / does nothing | Entity ids differ from the files (especially `number.area_tecnica_…_ac_limite_potenza`) | Check *Developer tools → States* and replace the ids ([list](home-assistant.md#8-entities-to-adapt)) |
| Selector options `On`/`Off` look like `true`/`false` | Options not quoted in YAML | Quote them: `"On"`, `"Off"` |
| Automation 04 error "entity not found" | Automation 02 was renamed | Restore the alias or update the id in automation 04 |
| Air conditioner never starts | 15-min minimum surplus < 400 W, sun up for less than 1 h, windows open, outdoor temperature outside the thresholds, selector `Off` | Check each condition in *Developer tools → Template* |
| Starts, then stops after a few minutes | Mean surplus < 100 W at minimum power | Surplus too low for the unit's minimum consumption: see [tuning](how-it-works.md#tuning-for-your-air-conditioner) |
| Air conditioner stays at the minimum power | Surplus is just enough, or last change < 7 min ago | Normal: increases are limited to +10 % every 7 minutes |
| Unit turned off unexpectedly with a temperature message | Outdoor temperature sensor and forecast both unavailable → 0 °C | Fix the sensor or the weather integration |
| Surplus always negative or always 0 | Wrong sign convention / MQTT topic | Check `sensor.ritorno_alla_rete_potenza`: positive must mean export |
| Statistics sensors show `unknown` | Not enough samples yet, or the source sensor is not numeric | Wait for 15 minutes; check the source sensor |
| No push notification | Per-phone switch is off, wrong `notify.mobile_app_…` name | Check the switches and the service names in *Developer tools → Actions* |
| No voice message | `tts.google_say` not available | Replace it with the TTS service you use (for example `tts.speak`) and adapt the `media_player` |

## Useful checks (Developer tools → Template)

```jinja
{{ states('sensor.ritorno_rete_potenza_minima_15m') }}
{{ states('sensor.ritorno_rete_potenza_media_5m') }}
{{ states('binary_sensor.finestre_casa') }}
{{ states('sensor.meteo_temperature_l3') }} / {{ state_attr('weather.forecast_home', 'temperature') }}
{{ states('input_number.limite_potenza_clima_memoria') }}
```

If the issue persists, open a GitHub issue with: the air conditioner model, the ESPHome version, the relevant part of
the ESPHome log and the automation trace (*Settings → Automations → ⋮ → Traces*). **Remove passwords, keys and
personal names** before posting.
