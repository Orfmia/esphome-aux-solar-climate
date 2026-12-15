# Configurazione Home Assistant

[🇬🇧 English](home-assistant.md) · 🇮🇹 Italiano

## 1. Ordine di installazione

1. Dispositivo ESPHome adottato in HA (vedi [guida hardware](hardware.it.md)).
2. [Sensore di surplus](#2-il-sensore-di-surplus) → `sensor.ritorno_alla_rete_potenza`
3. [Sensori statistici](#3-sensori-statistici)
4. [Helper di input](#4-helper-di-input) (selettore + memoria del limite di potenza)
5. [Gruppo finestre](#5-gruppo-finestre)
6. [Script di notifica](#6-script-di-notifica)
7. [Automazioni](#7-automazioni) 01 → 04
8. [Adatta gli entity id](#8-entità-da-adattare)

## 2. Il sensore di surplus

Tutto il sistema è guidato da un solo numero: la potenza immessa in rete, in watt.

| Valore | Significato |
|--------|-------------|
| positivo | surplus fotovoltaico immesso in rete |
| negativo | potenza prelevata dalla rete (la produzione non basta) |

Nell'installazione di riferimento è calcolato da un **ESP32 che legge un contatore PZEM** e pubblicato via **MQTT**
(`homeassistant/helpers/mqtt_surplus_sensor.yaml`). Il firmware di quel contatore non fa parte di questo repository:
va bene qualsiasi fonte, purché l'entità `sensor.ritorno_alla_rete_potenza` rispetti la convenzione dei segni.

Alternativa con un template sensor da un contatore bidirezionale già presente
(qui `sensor.grid_power` è positivo in **prelievo**, quindi viene invertito):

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

Adatta la formula se il tuo contatore usa il segno opposto, o se vuoi calcolare il surplus come
`produzione − consumo della casa`.

## 3. Sensori statistici

`homeassistant/helpers/statistics_sensors.yaml` crea:

| Entità | Caratteristica | Finestra | Usato per |
|--------|----------------|----------|-----------|
| `sensor.ritorno_rete_potenza_minima_15m` | minimo | 15 min | decisione di **accensione** (surplus stabile) |
| `sensor.ritorno_rete_potenza_media_5m` | media | 5 min | **modulazione** e **spegnimento** |

Si possono creare anche da *Impostazioni → Dispositivi e servizi → Helper → Statistiche*, con la stessa
caratteristica e la stessa *max age*. Gli entity id risultanti devono coincidere con la tabella.

## 4. Helper di input

`homeassistant/helpers/input_helpers.yaml`:

- `input_select.attivazione_clima_automatico` – opzioni **`On`, `Estate`, `Inverno`, `Off`**
  (in YAML metti gli apici: `On`/`Off` senza apici diventano booleani).
  - `On`: freddo e caldo, scelti in base alla temperatura esterna
  - `Estate`: solo freddo · `Inverno`: solo caldo
  - `Off`: gestione automatica disattivata
- `input_number.limite_potenza_clima_memoria` – 30…100 %, ricorda l'ultimo limite di potenza inviato all'unità
  (il number di ESPHome, dal punto di vista dell'automazione, si può solo scrivere).

## 5. Gruppo finestre

`homeassistant/helpers/window_group.yaml` crea `binary_sensor.finestre_casa`, **on** quando *almeno una* finestra è
aperta. Sostituisci i membri con i tuoi sensori. Non hai sensori finestra? Crea il gruppo con un solo membro fittizio
oppure rimuovi la logica finestre dalle automazioni.

## 6. Script di notifica

`homeassistant/scripts/messaggistica_condizionata.yaml` espone `script.messaggistica_condizionata` con i campi
`titolo`, `messaggio` e `abilita_tts`.

Nell'esempio quattro switch (`switch.notify_phone_*`) abilitano le notifiche push su quattro smartphone tramite l'app
Companion (`notify.mobile_app_phone_*`), mentre `abilita_tts` pronuncia il messaggio anche su uno smart speaker
(`tts.google_say` su `media_player.cucina`). **Tutti i nomi sono segnaposto**: sostituiscili, elimina gli smartphone che
non servono, oppure tieni una sola chiamata `notify`. Le automazioni dipendono solo dal nome dello script e dai suoi
tre campi.

## 7. Automazioni

Crea ogni file come nuova automazione (*Impostazioni → Automazioni → Crea → Modifica in YAML*) oppure inseriscile in
`automations.yaml`.

| File | Alias |
|------|-------|
| `01_paracadute_reset_manuale.yaml` | Clima Auto: 01 - Paracadute e Reset Manuale |
| `02_gestione_unificata_isteresi.yaml` | Clima Auto: 02 - Gestione Unificata con Isteresi (400W/100W) |
| `03_avviso_finestre_aperte.yaml` | Clima Auto: 03 - Avviso Finestre Aperte |
| `04_sincronizzazione_abilitazione.yaml` | Clima Auto: 04 - Sincronizzazione Abilitazione Automazione |

> L'automazione 04 accende/spegne la 02 tramite entity id:
> `automation.clima_auto_02_gestione_unificata_con_isteresi_400w_100w`.
> Home Assistant costruisce quell'id dall'alias, quindi **non rinominare la 02**, oppure aggiorna la 04.

## 8. Entità da adattare

Apri *Strumenti per sviluppatori → Stati* e cerca gli id reali nel tuo sistema.

| Entità nei file | Cos'è | Dove si usa |
|-----------------|-------|-------------|
| `climate.esphome_condizionatore_climatizzatore_aux` | Entità clima del dispositivo ESPHome | 01, 02, 03 |
| `number.area_tecnica_esphome_condizionatore_ac_limite_potenza` | Slider "AC Limite Potenza". Il prefisso `area_tecnica_` deriva da come sono nominati area/dispositivo nell'installazione di riferimento: **il tuo sarà probabilmente diverso** | 01, 02 |
| `input_select.attivazione_clima_automatico` | Selettore di modo | 01, 02, 03, 04 |
| `input_number.limite_potenza_clima_memoria` | Memoria del limite di potenza | 01, 02 |
| `sensor.ritorno_alla_rete_potenza` | Surplus (sorgente) | statistiche |
| `sensor.ritorno_rete_potenza_minima_15m` / `_media_5m` | Statistiche | 02, 03 |
| `binary_sensor.finestre_casa` | Gruppo finestre | 02, 03 |
| `sensor.meteo_temperature_l3` | **Temperatura esterna** da una piccola stazione meteo | 02, 03 |
| `weather.forecast_home` | Previsioni meteo, usate come **ripiego** per la temperatura esterna | 02, 03 |
| `script.messaggistica_condizionata` | Notifiche | 02, 03 |
| `sun.sun` | Posizione del sole (integrata) | 02 |

### Temperatura esterna e ripiego

Le automazioni 02 e 03 leggono la temperatura esterna da `sensor.meteo_temperature_l3`. Se quel sensore è
`unknown`, `unavailable`, `none` o vuoto, ripiegano sull'attributo `temperature` di `weather.forecast_home`.
Se manca anche quello, il valore diventa **0 °C**, cioè "nessun modo valido": un clima acceso viene spento e nessuno
viene avviato. Se non hai una stazione meteo, punta la prima entità a un qualsiasi sensore di temperatura esterna –
per esempio l'entità *AC Temp Esterna* esposta dal dispositivo ESPHome (si aggiorna solo con l'unità alimentata) –
oppure affidati alla sola previsione.

## 9. Dashboard di panoramica (opzionale)

`homeassistant/dashboard/clima_auto_overview.yaml` è un'unica scheda *vertical stack* con:

|   |   |
|-----------------|-------|
| **Analisi e diagnosi** – una scheda markdown che legge gli stessi ingressi delle automazioni e spiega a parole  *perché* il clima è nello stato attuale: `Off`, pausa notturna, finestre aperte (e quali), surplus critico,  attesa di un surplus stabile, attesa della temperatura esterna giusta, troppo freddo per il riscaldamento, rampa  soft-start, funzionamento normale o pronto all'avvio. La scheda termostato del clima e una timeline storica delle finestre |  <img src="docs/images/D1.png"> |
| **Gestione Clima Auto**: selettore di modo, finestre, limite di potenza memorizzato, potenza inverter, surplus minimo/medio |  <img src="docs/images/D2.png"> |
| **Diagnostica del climatizzatore**: compressore, temperature esterna e fluido, potenza inverter, velocità ventola, sbrinamento, segnale Wi-Fi, alette, uptime |  <img src="docs/images/D3.png"> |
|grafici storici: surplus istantaneo / medio 5 min / minimo 15 min a confronto con potenza inverter e limite di potenza|<img src="docs/images/D4.png">|

Per usarla: *Modifica dashboard → Aggiungi scheda → Manuale*, incolla il file e sostituisci gli entity id con i tuoi
(vedi [entità da adattare](#8-entità-da-adattare)). Gli id `sensor.area_tecnica_esphome_condizionatore_ac_*`
dipendono dai nomi area/dispositivo dell'installazione di riferimento.

> La scheda di diagnosi ripete le soglie dell'automazione 02 (400 W, 100 W, 27,5 °C, 17 °C, 7 °C, setpoint
> 25 °C / 31 °C). Se le cambi nell'automazione, cambiale anche nella scheda.
