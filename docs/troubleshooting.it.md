# Risoluzione dei problemi

[🇬🇧 English](troubleshooting.md) · 🇮🇹 Italiano

## Hardware / ESPHome

| Sintomo | Causa probabile | Cosa fare |
|---------|-----------------|-----------|
| Dispositivo online ma l'entità clima non ha dati / non reagisce | TX e RX non incrociati, parametri seriali errati, level shifter cablato male | Controlla la tabella di cablaggio; la seriale deve essere 4800 8E1; TX del clima → GPIO3, GPIO1 → RX del clima |
| Impossibile caricare via USB / upload fallisce | Fili di segnale ancora collegati a GPIO1/GPIO3 | Scollega i due fili, carica, ricollega |
| Nessun log sulla console seriale | Normale: `logger: baud_rate: 0` | Leggi i log via Wi-Fi (`esphome logs condizionatore`) |
| L'ESP32 si riavvia / instabile | Uscita del buck diversa da 5,0 V, alimentazione rumorosa | Regola il buck con il multimetro; aggiungi un piccolo filtro LC / condensatori sul ramo 5 V |
| Il buck dà più di 5 V o non riduce | È stato usato un modulo boost | Usa un modulo step-down (MP1584, LM2596, mini-360) |
| Componente non trovato in compilazione | Il componente esterno non è stato scaricato | Controlla l'accesso a internet dell'host ESPHome; la sorgente è `github.com/GrKoR/esphome_aux_ac_component` |
| Modello che non funziona | Non presente nella lista dei supportati | Controlla la lista di compatibilità upstream e apri una issue lì |

## Home Assistant

| Sintomo | Causa probabile | Cosa fare |
|---------|-----------------|-----------|
| L'automazione 02 segnala un'entità non disponibile / non fa nulla | Gli entity id sono diversi da quelli dei file (soprattutto `number.area_tecnica_…_ac_limite_potenza`) | Controlla *Strumenti per sviluppatori → Stati* e sostituisci gli id ([elenco](home-assistant.it.md#8-entità-da-adattare)) |
| Le opzioni `On`/`Off` del selettore appaiono come `true`/`false` | Opzioni senza apici in YAML | Mettile tra apici: `"On"`, `"Off"` |
| L'automazione 04 dà errore "entità non trovata" | L'automazione 02 è stata rinominata | Ripristina l'alias o aggiorna l'id nella 04 |
| Il clima non parte mai | Minimo di surplus a 15 min < 400 W, sole alto da meno di 1 h, finestre aperte, temperatura esterna fuori soglia, selettore `Off` | Verifica ogni condizione in *Strumenti per sviluppatori → Modelli* |
| Parte e dopo pochi minuti si ferma | Media del surplus < 100 W anche alla potenza minima | Surplus troppo basso per il consumo minimo dell'unità: vedi [taratura](how-it-works.it.md#taratura-per-il-tuo-climatizzatore) |
| Il clima resta alla potenza minima | Il surplus è appena sufficiente, o l'ultima modifica è di meno di 7 min fa | Normale: gli aumenti sono limitati a +10 % ogni 7 minuti |
| L'unità si spegne di colpo con un messaggio sulla temperatura | Sensore di temperatura esterna e previsione entrambi non disponibili → 0 °C | Ripara il sensore o l'integrazione meteo |
| Surplus sempre negativo o sempre 0 | Convenzione dei segni / topic MQTT errati | Controlla `sensor.ritorno_alla_rete_potenza`: positivo deve significare immissione in rete |
| I sensori statistici mostrano `unknown` | Campioni insufficienti, o il sensore sorgente non è numerico | Attendi 15 minuti; controlla il sensore sorgente |
| Nessuna notifica push | Lo switch dello smartphone è spento, nome `notify.mobile_app_…` errato | Controlla gli switch e i nomi dei servizi in *Strumenti per sviluppatori → Azioni* |
| Nessun messaggio vocale | `tts.google_say` non disponibile | Sostituiscilo con il servizio TTS che usi (per esempio `tts.speak`) e adatta il `media_player` |

## Controlli utili (Strumenti per sviluppatori → Modelli)

```jinja
{{ states('sensor.ritorno_rete_potenza_minima_15m') }}
{{ states('sensor.ritorno_rete_potenza_media_5m') }}
{{ states('binary_sensor.finestre_casa') }}
{{ states('sensor.meteo_temperature_l3') }} / {{ state_attr('weather.forecast_home', 'temperature') }}
{{ states('input_number.limite_potenza_clima_memoria') }}
```

Se il problema persiste, apri una issue su GitHub con: il modello del climatizzatore, la versione di ESPHome, la parte
rilevante del log ESPHome e la traccia dell'automazione (*Impostazioni → Automazioni → ⋮ → Tracce*). **Rimuovi
password, chiavi e nomi personali** prima di pubblicare.
