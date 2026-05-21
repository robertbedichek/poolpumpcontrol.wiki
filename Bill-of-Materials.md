

## Electronics

### Microcontroller

- **SparkFun RedBoard Plus - ATmega328P microcontroller with Optiboot (UNO) Bootloader - Qwiic Connect System
- **Gikfun Screw Shield Expansion Board for Arduino UNO R3 EK7007

### I²C peripherals

- SparkFun Qwiic Quad Relay
- SparkFun 20x4 SerLCD - RGB Backlight (Qwiic) - Black on Red/Green/Blue Display Communicate with Serial I2C
### Sensors

- BOJACK TMP36 Temperature Sensors 3 Pin TMP36GZ High Precision Celsius Temperature Sensor (beware of counterfeit sensors from other vendors!) assembly for pool water, one for ambient air
- 0–5VDC pressure transducer** G1/4 Pressure Transducer Sensor, Stainless Steel, 5V Input, 0.5-4.5V Output, for Water Gas Oil, 0-10PSI — mounted on top of the filter canister, threaded into a tee fitting

### Signal conditioning

- Optoisolator** [Optocoupler Isolation Board, Icstation DC 12V Optocoupler Isolation Module EL817 1 Channel Opto PNP NPN Signal Converter, Isolator High-Level Trigger 80KHz] — isolates the diverter request input
  from the separate solar thermal controller
- Series 1K ohm resistors and 100 nF ceramic capacitors on analog inputs for RC filtering and input protection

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

- **DriverGenius NT50 USB 2.0 Ethernet Extender Over Cat5e/Cat6/CAT7 - USB Network RJ45 Extender Repeater

### Enclosure and mechanicals


- [MAKERELE Outdoor Junction Box ABS Plastic Waterproof Universal Electrical Project Box Grey Enclosure with Transparent Cover
- Hookup wire, terminal strips, wire labels

## Pool equipment (existing, controlled by this system)

- **Main pool pump** [Note: brand, HP, model]
- **Boost pump** [Note: brand, HP, model]
- **Three-way motorized diverter valve** [Note: brand, model]
- **Filter and pressure gauge** [Note: brand, model]
- **Rooftop solar thermal panels** [Note: brand, square footage]

## Host computing

- **M3 Mac mini** — runs `gobble_poolpumpcontrol.py` telemetry parser and forwards to server in DigitalOcean running Linux/nginx
