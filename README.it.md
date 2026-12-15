# ESPHome AUX Climatizzatore + Surplus Fotovoltaico per Home Assistant

[🇬🇧 English](README.md) · 🇮🇹 Italiano

Controlla un **climatizzatore AUX** [o altri compatibili](docs/COMPATIBILITA.md) da Home Assistant con un ESP32 ed ESPHome e fallo funzionare
**con il surplus del fotovoltaico**: il clima parte quando i pannelli esportano abbastanza potenza,
modula il limite di potenza seguendo il surplus e si ferma quando il surplus finisce o se una finestra è aperta.

Il progetto non preclude il normale funzionamento del climatizzatore ma si limita ad intervenire e sfruttare l'energia elettrica in surplus quando il climatizzatore è spento


> ⚠️ **Avvertenza.** Progetto amatoriale condiviso così com'è, senza alcuna garanzia. Colleghi una scheda
> autocostruita alla porta di servizio del climatizzatore: lo fai a tuo rischio e potrebbe far decadere la garanzia.
> È coinvolta solo bassa tensione (12 V), ma non intervenire mai sulla parte a 230 V. Vedi la [licenza](LICENSE).

## Cosa trovi

- **Firmware ESPHome** che espone a Home Assistant tutto il protocollo AUX (entità clima, ventola, swing, preset,
  temperature interna/esterna/fluido/compressore, sbrinamento, potenza inverter, alette, display LED) più uno
  **slider di limite potenza** (30–100 %). Basato sull'ottimo
  [GrKoR/esphome_aux_ac_component](https://github.com/GrKoR/esphome_aux_ac_component).
- **4 automazioni Home Assistant** che fanno seguire al clima il surplus solare:

  | # | Automazione | Compito |
  |---|-------------|---------|
  | 01 | Paracadute e reset manuale | Riporta la potenza al 100 % quando si esce dall'automatico, al riavvio di HA, al tramonto o con accensione manuale |
  | 02 | Gestione unificata con isteresi | Accensione (≥ 400 W per 15 min), modulazione del limite di potenza, spegnimento (< 100 W) |
  | 03 | Avviso finestre aperte | Notifica quando le condizioni sono buone ma le finestre sono aperte |
  | 04 | Sincronizzazione abilitazione | Abilita o disabilita l'automazione 02 da un unico selettore (`On / Estate / Inverno / Off`) |

- Uno **script di notifica** (smartphone + sintesi vocale su smart speaker).
- Una **dashboard di panoramica** pronta all'uso che spiega a parole perché il clima è acceso, in attesa o spento
  (surplus, finestre, temperatura esterna, rampa), con diagnostica e grafici storici.
- **Guida hardware** e [schema di cablaggio](docs/images/wiring.svg) ridisegnato.

## Come funziona in un minuto
<img src="docs/images/logica_AUX.jpeg" alt="Descrizione">


```
Pannelli FV ─► PZEM + ESP32 ─► MQTT ─► sensor.ritorno_alla_rete_potenza (W, + export / − prelievo)
                                        ├─► minimo su 15 min ─► decide l'ACCENSIONE (≥ 400 W)
                                        └─► media su 5 min   ─► modula / SPEGNE (< 100 W)

Temperatura esterna (stazione meteo, ripiego: previsione) ─► Estate: freddo ≥ 27,5 °C · Inverno: caldo 7…17 °C
Gruppo finestre aperte > 1 min ─► spegne / non accende

Home Assistant ─► ESPHome (ESP32) ─► UART 4800 8E1 ─► climatizzatore AUX
```

Dettagli: [docs/how-it-works.it.md](docs/how-it-works.it.md).

## Struttura del repository

```
esphome/                 YAML ESPHome + secrets.yaml.example
homeassistant/
  automations/           automazioni Clima Auto 01…04
  scripts/               script di notifica (esempio)
  helpers/               sensore MQTT, sensori statistici, helper di input, gruppo finestre
  dashboard/             dashboard di panoramica "Clima Auto" (scheda manuale da incollare in una dashboard)
docs/
  hardware.it.md         componenti, cablaggio, flash
  home-assistant.it.md   helper, entità da adattare, ordine di installazione
  how-it-works.it.md     logica, formule, guida alla taratura
  troubleshooting.it.md  problemi comuni
  images/wiring.svg      schema di cablaggio
```

(Ogni documento esiste anche in inglese: `*.md`.)

## Avvio rapido

1. **Costruisci l'interfaccia** → [docs/hardware.it.md](docs/hardware.it.md) (ESP32 DevKit + convertitore buck + level shifter).
2. **Carica ESPHome**: copia `esphome/secrets.yaml.example` in `secrets.yaml`, compilalo e installa
   `esphome/condizionatore.yaml` (primo caricamento via USB, poi OTA). Adotta il dispositivo in Home Assistant.
3. **Crea helper, sensori e gruppo** → [homeassistant/helpers](homeassistant/helpers) e
   [docs/home-assistant.it.md](docs/home-assistant.it.md).
4. **Crea lo script di notifica** → [homeassistant/scripts](homeassistant/scripts) (adatta i nomi).
5. **Importa le quattro automazioni** → [homeassistant/automations](homeassistant/automations)
   (mantieni gli alias: la 04 dipende dall'entity id della 02).
6. **Adatta gli entity id** e i **valori di potenza al tuo climatizzatore** (`potenza_max_clima`, soglie):
   vedi [Taratura](docs/how-it-works.it.md#taratura-per-il-tuo-climatizzatore).
7. Imposta `Attivazione Clima Automatico` su `On`, `Estate` o `Inverno`.
8. *(Opzionale)* Aggiungi la [dashboard di panoramica](homeassistant/dashboard/clima_auto_overview.yaml)
   (vedi [docs/home-assistant.it.md](docs/home-assistant.it.md#9-dashboard-di-panoramica-opzionale)).

## Requisiti

- Home Assistant (versione recente, sintassi YAML "triggers/actions") e integrazione ESPHome (ESPHome ≥ 2026.4.0)
- Un climatizzatore AUX supportato da `aux_ac` – vedi la
  [lista di compatibilità upstream](https://github.com/GrKoR/esphome_aux_ac_component)
- Una misura della **potenza immessa in rete** (qualsiasi fonte, vedi [docs/home-assistant.it.md](docs/home-assistant.it.md))
- Opzionali: sensore di temperatura esterna, sensori porte/finestre, smart speaker, app Companion per le notifiche

## Testato con

- AUX **ASW-H12C5A4/CAR3DI-EU** (12 000 BTU, 3,5 kW freddo, assorbimento 1,10 kW in caldo / 1,18 kW in freddo) –
  parente stretto di `ASW-H12C5A4/CAR3DI-B8-5` presente nella lista upstream.
- ESP32 DevKit WROOM-32 con ESPHome (framework esp-idf).

Altri modelli AUX possono funzionare: consulta la lista upstream e condividi i tuoi risultati con una issue o una pull request.

## Crediti

- [GrKoR/esphome_aux_ac_component](https://github.com/GrKoR/esphome_aux_ac_component) – il componente ESPHome
  che fa tutto il lavoro sul protocollo. Questo progetto si limita a configurarlo e usarlo.
- Le community di ESPHome e Home Assistant.

## Licenza

[GPL-3.0](LICENSE)
