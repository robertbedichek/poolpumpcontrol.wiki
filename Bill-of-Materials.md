[Note: Rob — please verify quantities, model numbers, and add vendor links.
I've reconstructed this from what's evident in the code; some specifics
are guesses.]

## Electronics

### Microcontroller

- **SparkFun RedBoard** (ATmega328P, Arduino Uno-compatible) — main controller

### I²C peripherals

- **SparkFun Qwiic Quad Relay** (mechanical, low-voltage) — switches the
  four output loads
- **SparkFun 4×20 SerLCD** — operator display

### Sensors

- **LM36 temperature sensors** (×3) — two in a single waterproof probe
  assembly for pool water, one for ambient air
- **0–5VDC pressure transducer** [Note: model number?] — mounted on top
  of the filter canister, threaded into a tee fitting

### Signal conditioning

- **Optoisolator** [Note: type?] — isolates the diverter request input
  from the separate solar thermal controller
- Series resistors and ceramic capacitors on analog inputs for RC
  filtering [Note: values currently installed?]

### User interface

- **Momentary pushbutton** (red, panel mount) — main pump toggle
- **Four-key membrane keypad** [Note: specific model?] — diagnostic
  mode entry

### Power switching (downstream of the Qwiic Quad Relay)

- **240VAC contactor** [Note: brand/model?] — switches power to the
  pool pump motor; 12VDC coil driven by Relay 1
- **Boost pump relay** [Note: model?] — driven by Relay 2
- **Solid-state relay** [Note: model?] — switches 240VAC to the 24VAC
  transformer, driven by Relay 3
- **Single-pole double-throw relay** [Note: model?] — selects diverter
  valve direction, driven by Relay 4

### Power supplies

- **12VDC supply** — powers the Arduino, relays, and contactor coil
- **24VAC transformer** [Note: rating?] — powers the diverter valve motor

### Connectivity

- **USB cable** from RedBoard to host Mac mini for telemetry
- [Note: anything else? Future RS-485 referenced in code comments]

### Enclosure and mechanicals

- [Note: enclosure brand/model, mounting hardware]
- Hookup wire, terminal strips, wire labels

## Pool equipment (existing, controlled by this system)

- **Main pool pump** [Note: brand, HP, model]
- **Boost pump** [Note: brand, HP, model]
- **Three-way motorized diverter valve** [Note: brand, model]
- **Filter and pressure gauge** [Note: brand, model]
- **Rooftop solar thermal panels** [Note: brand, square footage]

## Host computing

- **M3 Mac mini** — runs `gobble_poolpumpcontrol.py` telemetry parser
  and serves logs/graphs
