# Hardware guide

🇬🇧 English · [🇮🇹 Italiano](hardware.it.md)

![Wiring diagram](images/wiring.svg)

## Parts list

| Part | Notes |
|------|-------|
| ESP32 DevKit (WROOM-32), 30 or 38 pin | The firmware uses `variant: ESP32` and the UART0 pins GPIO1 (TX) / GPIO3 (RX) |
| DC-DC **step-down (buck)** module 12 V → 5 V | e.g. MP1584, LM2596 or mini-360. Must be a *buck*, not a boost (MT3608 / XL6009 cannot lower the voltage) |
| Bidirectional logic level shifter 5 V ↔ 3.3 V, 4 channels (BSS138) | Only 2 channels are used |
| Connector / cable for the AUX service port | 4 wires: +12 V, GND, RX, TX |
| Dupont wires, small enclosure | |
| *(optional)* small LC filter on the 5 V rail | Reduces noise from the switching converter |

## Wiring

| From | To |
|------|----|
| AUX **+12 V** | Buck **IN+** |
| AUX **GND** | Buck **IN−** and level shifter **GND** |
| Buck **OUT+** (5.0 V) | ESP32 **VIN** and level shifter **HV** |
| Buck **OUT−** | ESP32 **GND** |
| ESP32 **3V3** | Level shifter **LV** |
| AUX **TX** | Level shifter **HV1** → **LV1** → ESP32 **GPIO3 (RX0)** |
| ESP32 **GPIO1 (TX0)** | Level shifter **LV2** → **HV2** → AUX **RX** |

Serial settings: **4800 baud, 8 data bits, even parity, 1 stop bit (8E1)**.

### Step by step

1. Wire only the 12 V input and the buck converter first.
2. With a multimeter, adjust the buck output to **5.0 V**.
3. Switch everything off, connect the ESP32 (VIN/GND), the level shifter and the two signal lines.
4. Double-check that TX/RX are **crossed** (AC TX → ESP RX, ESP TX → AC RX).
5. Connect to the AUX service port and power up.

### Important notes

- **Pin order of the AUX connector.** It may differ between models. Verify the pin functions before connecting
  (measure the 12 V pin and the GND first).
- **UART0 is shared with USB.** GPIO1/GPIO3 are also used by the USB-serial chip of the DevKit. For the first flash,
  disconnect the two signal wires from the level shifter, flash over USB, then reconnect. Later updates go over
  the air (OTA).
- **Do not power the ESP32 from USB and from VIN at the same time** unless your board has the protection diode;
  when in doubt, disconnect the 5 V line while the USB cable is plugged in.
- `logger: baud_rate: 0` disables logging on the hardware UART so that log text does not disturb the AC protocol.
  Read logs over the network (ESPHome dashboard / `esphome logs`).
- The service port is only 12 V low voltage, but the air conditioner itself is on mains: switch it off at the
  breaker if you have to open anything.

## Flashing and first start

1. Copy `esphome/secrets.yaml.example` to `esphome/secrets.yaml` and fill it in (Wi-Fi, API key).
2. Compile and flash `esphome/condizionatore.yaml` (USB, signal wires disconnected).
3. Reconnect the signal wires and power the unit through the AUX port.
4. In Home Assistant, accept the discovered ESPHome device (you need the API key from `secrets.yaml`).
5. Check that the climate entity shows the room temperature and that mode/temperature changes reach the unit.

## Alternative: custom PCB with ESP32-S3

A custom PCB with an ESP32-S3 module and a TPS562203 buck regulator also works in principle, but the YAML in this
repository is written for the classic ESP32 (`variant: ESP32`, GPIO1/GPIO3). With an S3 you must change the variant
and choose valid UART pins. No PCB design is distributed here.

## Compatibility

The air conditioner must speak the protocol supported by `aux_ac`. The maintained list of tested and non-compatible
models is in the upstream repository:
<https://github.com/GrKoR/esphome_aux_ac_component>.

Tested here: **AUX ASW-H12C5A4/CAR3DI-EU**.
