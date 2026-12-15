# How it works

🇬🇧 English · [🇮🇹 Italiano](how-it-works.it.md)

## Idea

An inverter air conditioner can run at a reduced power. The ESPHome component exposes a **power limit** (30–100 %).
Home Assistant uses it as a "throttle": the air conditioner runs at the minimum when the surplus is just enough, and
the limit is raised or lowered so that the PV surplus is consumed by the air conditioner instead of being exported.

## Inputs

| Input | Source | Used for |
|-------|--------|----------|
| Surplus, minimum of 15 min | statistics on the surplus sensor | decide to **start** (stable, conservative) |
| Surplus, mean of 5 min | statistics on the surplus sensor | **modulate** and **stop** (more reactive) |
| Outdoor temperature | weather station, fallback forecast | choose cool / heat / nothing |
| Windows group | binary sensor group | block / stop when open for more than 1 minute |
| Mode selector | `input_select` | `On`, `Estate`, `Inverno`, `Off` |
| Sun | `sun.sun` | work only during the day |

## Mode selection

| Selector | Outdoor temp | Result |
|----------|--------------|--------|
| `On` / `Estate` | ≥ 27.5 °C | **cool**, final setpoint 25 °C |
| `On` / `Inverno` | between 7 °C and 17 °C | **heat**, final setpoint 31 °C |
| anything else | – | no mode → the air conditioner is not started (and is stopped if running) |

Below 7 °C heating is not allowed by the automation (safety / efficiency limit of the heat pump).

## Automation 02 step by step

Runs every 3 minutes while the sun is up, when the selector changes, and when a window stays open for 1 minute.
It runs only if the sun has been above the horizon for **at least 1 hour** (the first hour after sunrise is skipped).
The first matching branch wins:

**A. Stop – the unit is running (`cool`/`heat`) and: selector is `Off`, or a window has been open ≥ 1 min, or no mode is valid for the outdoor temperature.**
Turn off, power limit back to 100 %, notification.

**B. Surplus too low – the unit is running and the 5-min mean is below 100 W.**
- If the limit is above the minimum (30 %) → drop to the minimum first (gives the surplus a chance to recover)
- else (already at minimum) → turn off, limit back to 100 %, notification

**C. Enough surplus – 5-min mean ≥ 100 W, valid mode, all windows closed.**
- *Unit off*: if the **15-min minimum ≥ 400 W** → start in the chosen mode; wait 2 s; initial setpoint =
  room temperature ∓ 1 °C (limited to the final setpoint); power limit = 30 %; notification
- *Unit running*: modulate the limit and step the setpoint:

```
consumption_estimate = limit% / 100 × potenza_max_clima
available            = consumption_estimate + surplus_5min_mean − 400 W
target_limit         = clamp( round(available / potenza_max_clima × 100), 30, 100 )

if target_limit > current_limit:   # going UP: slow
    if last change < 7 min ago:  keep current limit
    else:                        current_limit + 10   (never above target_limit)
else:                              # going DOWN: immediate
    limit = target_limit
```

The 400 W subtracted in `available` is a **reserve**: the controller tries to leave about 400 W of surplus
unused, so that clouds and house loads do not push you into grid import. The setpoint then moves by 0.5 °C per cycle
towards the final target (25 °C cooling, 31 °C heating), which makes the compressor ramp up gradually.

**Hysteresis.** Start needs a stable ≥ 400 W (15-min minimum), stop only happens below 100 W (5-min mean), and
before stopping the unit is first reduced to the minimum. This avoids frequent on/off cycles.

## Automation 01 – safety net

Waits 5 s, then sets the power limit to 100 % (both the ESPHome slider and the memory helper) when:
- the selector changes to `Off`
- Home Assistant starts
- the sun sets
- the unit is switched on from `off` **while the selector is `Off`** and the change was not caused by another
  automation/script (`context.parent_id` empty, i.e. a manual start)

So manual use of the air conditioner is never throttled by an old limit.
After sunset automation 02 no longer manages the unit: the limit returns to 100 % and the unit keeps its current state.

## Automation 03 – open windows warning

Fires when a window has been open for 1 minute **and** the 15-min minimum surplus is above 500 W **and** the air
conditioner is off **and** the selector is not `Off` **and** the outdoor temperature calls for cooling/heating
(same thresholds as automation 02). It sends a "Clima in attesa" notification and then waits 30 minutes (the
automation runs in `single` mode, so it cannot notify again during that time).

## Automation 04 – sync

Turns automation 02 **off** when the selector is `Off` and **on** for any other value.

## Tuning for your air conditioner

All parameters are in the first `variables:` block of automation 02:

| Variable | Default | Meaning |
|----------|---------|---------|
| `potenza_max_clima` | 1100 | **Rated input power (W) of your unit at 100 % limit** (nameplate) |
| `limite_minimo_potenza` | 30 | Lowest power limit (%); must match the min of the ESPHome slider and of the helper |
| `limite_massimo_potenza` | 100 | Highest power limit (%) |
| `soglia_accensione_surplus` | 400 | Surplus (W, 15-min minimum) needed to start; also the reserve kept during modulation |
| `soglia_spegnimento_surplus` | 100 | 5-min mean surplus (W) under which the unit is reduced / stopped |
| `passo_max_incremento` | 10 | Maximum increase of the limit per step (%) |
| `minuti_attesa_inverter` | 7 | Minimum minutes between two increases (lets the inverter settle) |
| `soglia_temp_est_estate` | 27.5 | Outdoor °C from which cooling is allowed |
| `soglia_temp_est_inverno` | 17 | Outdoor °C up to which heating is allowed |
| `soglia_temp_est_inverno_min` | 7 | Below this, heating is not started |
| `target_estate` / `target_inverno` | 25 / 31 | Final setpoints (°C) |
| `delta_temp_avvio` | 1 | Initial setpoint offset from room temperature (°C) |
| `step_temp_target` | 0.5 | Setpoint step per cycle (°C) |

### Keep power and thresholds consistent

The **minimum electrical consumption** of the unit is `limite_minimo_potenza % × potenza_max_clima`.
In the reference setup: 30 % × 1100 W = **330 W**, and the start threshold is **400 W**, just above it. If you have a
larger unit, raise both values in step:

| Unit input power | `potenza_max_clima` | Min. consumption at 30 % | Suggested `soglia_accensione_surplus` |
|------------------|---------------------|---------------------------|----------------------------------------|
| 1.1 kW (reference) | 1100 | 330 W | 400 |
| 1.8 kW | 1800 | 540 W | ~650 |
| 2.5 kW | 2500 | 750 W | ~900 |

(Rule of thumb: start threshold ≈ minimum consumption + 20 %.) Also update the thresholds in automation 03
(`above: 500`, which is slightly higher than the start threshold) and, if you change `limite_minimo_potenza`, the
`min_value` of the ESPHome slider *AC Limite Potenza* and of `input_number.limite_potenza_clima_memoria`.

On the reference unit the nameplate says 1.10 kW in heating and 1.18 kW in cooling; 1100 W is used for both
modes as a slightly conservative approximation.

### Keep the summer/winter thresholds aligned

Automation 03 contains its own copy of the outdoor temperature thresholds (27.5 °C, 17 °C, 7 °C). If you change
them in automation 02, change them in automation 03 too.

## Known behaviours worth knowing

- **Manual start with the selector on `On`/`Estate`/`Inverno`.** If the unit is already in `cool` or `heat`, automation 02 manages it as well
  (modulation and stop), even if you started it by hand.
- **Other HVAC modes** (`dry`, `fan_only`, `heat_cool`) are not touched by automation 02.
- **Selector `Off`.** Automation 01 restores the 100 % limit, and automation 04 disables automation 02. The
  unit is not switched off by this: it simply goes back to normal manual use. In rare cases automation 02 may
  still run once on the selector change (before automation 04 disables it) and turn the unit off.
- **After sunset** automation 02 no longer runs and the unit keeps running as it is, at 100 % limit.
- **Both temperature sources unavailable** → 0 °C → no valid mode (see [Home Assistant setup](home-assistant.md)).
