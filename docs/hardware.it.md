# Guida hardware

[🇬🇧 English](hardware.md) · 🇮🇹 Italiano

![Schema di cablaggio](images/wiring.svg)

## Componenti

| Componente | Note |
|------------|------|
| ESP32 DevKit (WROOM-32), 30 o 38 pin | Il firmware usa `variant: ESP32` e i pin UART0 GPIO1 (TX) / GPIO3 (RX) |
| Modulo DC-DC **step-down (buck)** 12 V → 5 V | per esempio MP1584, LM2596 o mini-360. Deve essere un *buck*, non un boost (MT3608 / XL6009 non riducono la tensione) |
| Level shifter logico bidirezionale 5 V ↔ 3,3 V a 4 canali (BSS138) | Ne servono solo 2 canali |
| Connettore / cavo per la porta di servizio AUX | 4 fili: +12 V, GND, RX, TX |
| Cavetti Dupont, piccolo contenitore | |
| *(opzionale)* piccolo filtro LC sul ramo 5 V | Riduce il rumore del convertitore switching |

## Cablaggio

| Da | A |
|----|---|
| AUX **+12 V** | Buck **IN+** |
| AUX **GND** | Buck **IN−** e **GND** del level shifter |
| Buck **OUT+** (5,0 V) | ESP32 **VIN** e **HV** del level shifter |
| Buck **OUT−** | ESP32 **GND** |
| ESP32 **3V3** | **LV** del level shifter |
| AUX **TX** | Level shifter **HV1** → **LV1** → ESP32 **GPIO3 (RX0)** |
| ESP32 **GPIO1 (TX0)** | Level shifter **LV2** → **HV2** → AUX **RX** |

Impostazioni seriale: **4800 baud, 8 bit dati, parità pari, 1 bit di stop (8E1)**.

### Passo per passo

1. Collega prima solo l'ingresso a 12 V e il convertitore buck.
2. Con un multimetro, regola l'uscita del buck a **5,0 V**.
3. Spegni tutto, collega l'ESP32 (VIN/GND), il level shifter e le due linee di segnale.
4. Ricontrolla che TX/RX siano **incrociati** (TX del clima → RX dell'ESP, TX dell'ESP → RX del clima).
5. Collega alla porta di servizio AUX e alimenta.

### Note importanti

- **Ordine dei pin del connettore AUX.** Può cambiare da modello a modello. Verifica la funzione dei pin prima di
  collegare (misura prima il pin dei 12 V e il GND).
- **UART0 condivisa con l'USB.** GPIO1/GPIO3 sono usati anche dal chip USB-seriale del DevKit. Per il primo
  caricamento scollega i due fili di segnale dal level shifter, carica via USB e poi ricollegali. Gli aggiornamenti
  successivi avvengono via rete (OTA).
- **Non alimentare l'ESP32 contemporaneamente da USB e da VIN**, salvo che la scheda abbia il diodo di protezione;
  nel dubbio scollega la linea a 5 V mentre il cavo USB è inserito.
- `logger: baud_rate: 0` disattiva il log sulla UART hardware, così il testo del log non disturba il protocollo del
  clima. Leggi i log via rete (dashboard ESPHome / `esphome logs`).
- La porta di servizio è solo a 12 V, ma il climatizzatore è a 230 V: se devi aprire qualcosa, togli corrente dal
  magnetotermico.

## Caricamento e primo avvio

1. Copia `esphome/secrets.yaml.example` in `esphome/secrets.yaml` e compilalo (Wi-Fi, chiave API).
2. Compila e carica `esphome/condizionatore.yaml` (USB, fili di segnale scollegati).
3. Ricollega i fili di segnale e alimenta la scheda dalla porta AUX.
4. In Home Assistant accetta il dispositivo ESPHome rilevato (serve la chiave API di `secrets.yaml`).
5. Verifica che l'entità clima mostri la temperatura ambiente e che i cambi di modo/temperatura arrivino all'unità.

## Alternativa: PCB dedicata con ESP32-S3

Una PCB dedicata con modulo ESP32-S3 e regolatore buck TPS562203 funziona in linea di principio, ma lo YAML di
questo repository è scritto per l'ESP32 classico (`variant: ESP32`, GPIO1/GPIO3). Con un S3 devi cambiare la
variante e scegliere pin UART validi. Qui non viene distribuito alcun progetto di PCB.

## Compatibilità

Il climatizzatore deve parlare il protocollo supportato da `aux_ac`. L'elenco aggiornato dei modelli testati e non
compatibili è nel repository upstream:
<https://github.com/GrKoR/esphome_aux_ac_component>.

Testato qui: **AUX ASW-H12C5A4/CAR3DI-EU**.
