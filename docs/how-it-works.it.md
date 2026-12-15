# Come funziona

[🇬🇧 English](how-it-works.md) · 🇮🇹 Italiano

## Idea

Un climatizzatore inverter può funzionare a potenza ridotta. Il componente ESPHome espone un **limite di potenza**
(30–100 %). Home Assistant lo usa come un "acceleratore": il clima lavora al minimo quando il surplus è appena
sufficiente, e il limite viene alzato o abbassato in modo che il surplus fotovoltaico sia consumato dal clima
invece di essere immesso in rete.

## Ingressi

| Ingresso | Sorgente | Usato per |
|----------|----------|-----------|
| Surplus, minimo su 15 min | statistiche sul sensore di surplus | decidere l'**accensione** (stabile, prudente) |
| Surplus, media su 5 min | statistiche sul sensore di surplus | **modulare** e **spegnere** (più reattivo) |
| Temperatura esterna | stazione meteo, ripiego previsione | scegliere freddo / caldo / niente |
| Gruppo finestre | gruppo di binary sensor | bloccare / spegnere se aperte per più di 1 minuto |
| Selettore di modo | `input_select` | `On`, `Estate`, `Inverno`, `Off` |
| Sole | `sun.sun` | lavorare solo di giorno |

## Scelta del modo

| Selettore | Temp. esterna | Risultato |
|-----------|---------------|-----------|
| `On` / `Estate` | ≥ 27,5 °C | **cool** (freddo), setpoint finale 25 °C |
| `On` / `Inverno` | tra 7 °C e 17 °C | **heat** (caldo), setpoint finale 31 °C |
| altro | – | nessun modo → il clima non parte (e si ferma se acceso) |

Sotto i 7 °C il riscaldamento non è consentito dall'automazione (limite di sicurezza / efficienza della pompa di calore).

## Automazione 02 passo per passo

Gira ogni 3 minuti con il sole sopra l'orizzonte, quando cambia il selettore e quando una finestra resta aperta per
1 minuto. Funziona solo se il sole è sopra l'orizzonte da **almeno 1 ora** (la prima ora dopo l'alba è esclusa).
Vince il primo ramo che corrisponde:

**A. Stop – l'unità è accesa (`cool`/`heat`) e: selettore `Off`, oppure finestra aperta da ≥ 1 min, oppure nessun modo valido per la temperatura esterna.**
Spegne, riporta il limite di potenza al 100 %, notifica.

**B. Surplus troppo basso – l'unità è accesa e la media a 5 min è sotto i 100 W.**
- Se il limite è sopra il minimo (30 %) → scende prima al minimo (dà al surplus la possibilità di riprendersi)
- altrimenti (già al minimo) → spegne, limite al 100 %, notifica

**C. Surplus sufficiente – media 5 min ≥ 100 W, modo valido, tutte le finestre chiuse.**
- *Unità spenta*: se il **minimo a 15 min ≥ 400 W** → accende nel modo scelto; attende 2 s; setpoint iniziale =
  temperatura ambiente ∓ 1 °C (limitato al setpoint finale); limite di potenza = 30 %; notifica
- *Unità accesa*: modula il limite e fa avanzare il setpoint:

```
consumo_stimato = limite% / 100 × potenza_max_clima
disponibile     = consumo_stimato + media_surplus_5min − 400 W
limite_target   = clamp( round(disponibile / potenza_max_clima × 100), 30, 100 )

se limite_target > limite_attuale:   # SALITA: lenta
    se ultima modifica < 7 min fa:  mantieni il limite attuale
    altrimenti:                     limite_attuale + 10   (mai oltre limite_target)
altrimenti:                          # DISCESA: immediata
    limite = limite_target
```

I 400 W sottratti in `disponibile` sono una **riserva**: il regolatore cerca di lasciare circa 400 W di surplus
inutilizzato, così nuvole e carichi della casa non ti portano a prelevare dalla rete. Il setpoint si sposta poi di
0,5 °C per ciclo verso il target finale (25 °C in freddo, 31 °C in caldo), così il compressore sale gradualmente.

**Isteresi.** Per accendere serve un ≥ 400 W stabile (minimo su 15 min), si spegne solo sotto i 100 W (media su 5 min)
e prima di spegnere l'unità viene ridotta al minimo. Così si evitano accensioni e spegnimenti frequenti.

## Automazione 01 – paracadute

Attende 5 s, poi porta il limite di potenza al 100 % (sia lo slider ESPHome sia l'helper di memoria) quando:
- il selettore passa a `Off`
- Home Assistant si avvia
- tramonta il sole
- l'unità viene accesa da `off` **mentre il selettore è `Off`** e il cambio non è stato causato da un'altra
  automazione/script (`context.parent_id` vuoto, cioè accensione manuale)

Così l'uso manuale del clima non viene mai frenato da un vecchio limite.
Dopo il tramonto l'automazione 02 non gestisce più l'unità: il limite torna al 100 % e l'unità resta nello stato in cui si trova.

## Automazione 03 – avviso finestre aperte

Scatta quando una finestra è aperta da 1 minuto **e** il minimo di surplus a 15 min supera i 500 W **e** il clima è
spento **e** il selettore non è `Off` **e** la temperatura esterna richiede freddo/caldo (stesse soglie
dell'automazione 02). Invia la notifica "Clima in attesa" e poi attende 30 minuti (l'automazione è in modalità
`single`, quindi non può notificare di nuovo in quel periodo).

## Automazione 04 – sincronizzazione

**Disattiva** l'automazione 02 quando il selettore è `Off` e la **attiva** per qualsiasi altro valore.

## Taratura per il tuo climatizzatore

Tutti i parametri sono nel primo blocco `variables:` dell'automazione 02:

| Variabile | Default | Significato |
|-----------|---------|-------------|
| `potenza_max_clima` | 1100 | **Potenza elettrica assorbita (W) della tua unità con limite al 100 %** (dati di targa) |
| `limite_minimo_potenza` | 30 | Limite di potenza minimo (%); deve coincidere con il minimo dello slider ESPHome e dell'helper |
| `limite_massimo_potenza` | 100 | Limite di potenza massimo (%) |
| `soglia_accensione_surplus` | 400 | Surplus (W, minimo su 15 min) necessario per accendere; è anche la riserva mantenuta in modulazione |
| `soglia_spegnimento_surplus` | 100 | Surplus medio a 5 min (W) sotto il quale l'unità viene ridotta / spenta |
| `passo_max_incremento` | 10 | Massimo aumento del limite per passo (%) |
| `minuti_attesa_inverter` | 7 | Minuti minimi tra due aumenti (lascia assestare l'inverter) |
| `soglia_temp_est_estate` | 27.5 | °C esterni da cui è consentito il freddo |
| `soglia_temp_est_inverno` | 17 | °C esterni fino a cui è consentito il caldo |
| `soglia_temp_est_inverno_min` | 7 | Sotto questo valore il caldo non parte |
| `target_estate` / `target_inverno` | 25 / 31 | Setpoint finali (°C) |
| `delta_temp_avvio` | 1 | Scarto iniziale del setpoint rispetto alla temperatura ambiente (°C) |
| `step_temp_target` | 0.5 | Passo del setpoint per ciclo (°C) |

### Mantieni coerenti potenza e soglie

Il **consumo elettrico minimo** dell'unità è `limite_minimo_potenza % × potenza_max_clima`.
Nell'installazione di riferimento: 30 % × 1100 W = **330 W**, e la soglia di accensione è **400 W**, appena sopra.
Con un'unità più grande alza insieme i due valori:

| Potenza assorbita dall'unità | `potenza_max_clima` | Consumo minimo al 30 % | `soglia_accensione_surplus` consigliata |
|------------------------------|---------------------|------------------------|------------------------------------------|
| 1,1 kW (riferimento) | 1100 | 330 W | 400 |
| 1,8 kW | 1800 | 540 W | ~650 |
| 2,5 kW | 2500 | 750 W | ~900 |

(Regola pratica: soglia di accensione ≈ consumo minimo + 20 %.) Aggiorna anche la soglia dell'automazione 03
(`above: 500`, leggermente più alta di quella di accensione) e, se cambi `limite_minimo_potenza`, il `min_value`
dello slider ESPHome *AC Limite Potenza* e di `input_number.limite_potenza_clima_memoria`.

Sull'unità di riferimento la targa riporta 1,10 kW in riscaldamento e 1,18 kW in raffrescamento; 1100 W è usato per
entrambi i modi come approssimazione leggermente prudente.

### Mantieni allineate le soglie estate/inverno

L'automazione 03 contiene una propria copia delle soglie di temperatura esterna (27,5 °C, 17 °C, 7 °C). Se le cambi
nell'automazione 02, cambiale anche nella 03.

## Comportamenti noti da conoscere

- **Accensione manuale con il selettore su `On`/`Estate`/`Inverno`.** Se l'unità è già in `cool` o `heat`, l'automazione 02
  la gestisce comunque (modulazione e spegnimento), anche se l'hai accesa a mano.
- **Altri modi HVAC** (`dry`, `fan_only`, `heat_cool`) non vengono toccati dall'automazione 02.
- **Selettore `Off`.** L'automazione 01 ripristina il limite al 100 % e la 04 disattiva la 02. L'unità non viene
  spenta da questo: torna semplicemente all'uso manuale normale. In rari casi la 02 potrebbe girare ancora una volta
  al cambio di selettore (prima di essere disattivata dalla 04) e spegnere l'unità.
- **Dopo il tramonto** l'automazione 02 non gira più e l'unità continua com'è, con limite al 100 %.
- **Entrambe le sorgenti di temperatura non disponibili** → 0 °C → nessun modo valido (vedi [configurazione Home Assistant](home-assistant.it.md)).
