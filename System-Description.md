The system has three logical jobs: run the main pool pump on a schedule
and on demand, run a boost pump that supplies pressure to a pool-cleaning
system, and route pool water either back to the pool or up through
rooftop solar thermal panels.

## Controller

This is the controller before installation, in early 2025.

<img alt="CF530F0C-A528-4818-BBDD-94C20AEAE93C_1_201_a" src="https://github.com/user-attachments/assets/b67f73f1-106c-44a7-87f7-0bd11e385c6d"/>

After installation and the addition of RC noise filters for the analog inputs, removal of the yellow button, and connection to sensors, power, and outputs.  

<img width="1000" height="847" alt="image" src="https://github.com/user-attachments/assets/2462a988-5d62-48bb-a522-db49c5b34c73" />



## Inputs

The controller has four analog inputs and three digital inputs.

- **Pool Temperature 1 and 2 (A0 and A1)** — a pair of TMP36 temperature sensor immersed in
  the pool water about a foot deep under the diving board. Output is
  0–5VDC, calibrated to give 10 mV per °C above a 500 mV reference at 0°C.

<img width="783" height="828" alt="image" src="https://github.com/user-attachments/assets/708888a5-fe3d-42a8-a430-b9cd7bb380d3" />

- **Pressure (A2)** — a 0–5VDC pressure sensor mounted on top of the
  filter canister. Calibrated empirically. Used both to detect overpressure
  conditions and to confirm the main pump is actually moving water before
  enabling the boost pump.

<img width="701" height="802" alt="image" src="https://github.com/user-attachments/assets/27229ffa-12a5-44d8-ac78-d4b2b3cb8696" />

- **Outside Temperature (A3)** — a third TMP36 sensing ambient air near
  the pool equipment, mostly used for telemetry and reference.

<img width="1037" height="473" alt="image" src="https://github.com/user-attachments/assets/76cc7abd-246b-42e5-8232-01968dfe866e" />

- **Diverter Request (D5)** — a digital input driven by an optoisolator
  from the separate solar thermal controller. When this input goes low,
  the solar thermal controller is requesting that pool water be routed
  through the roof panels for heating.
- **Red Button (D7)** — a momentary-contact pushbutton on the controller
  enclosure. Pressing it toggles the main pump on or off, subject to
  drain-down timing.  This button is not very useful and currently is
  tucked inside the controller enclosure, not normally used.  I may 
  remove it at some point.
<img width="137" height="152" alt="image" src="https://github.com/user-attachments/assets/ee7b20f1-3cca-46ff-9868-a415a096808a" />

- **Timer Switch (D8)** — a mechanical timer switch mounted on the
  outside of the house, used to schedule pool-cleaner runs. While the
  timer switch is closed, the main pump runs and the boost pump runs
  whenever pressure indicates the main pump has primed.

<img width="602" height="916" alt="image" src="https://github.com/user-attachments/assets/cecc0fc3-9c54-42d8-b765-6e28e4c7eb0f" />


There are also four keys on the controller enclosure
(Select, Enter, Plus, Minus) used for entering diagnostic modes and
adjusting time. The Select key cycles through operating modes (Normal,
Safe, Main Pump test, Boost Pump test, 24VAC test, Diverter test).

<img width="103" height="183" alt="image" src="https://github.com/user-attachments/assets/132a468f-c50e-4a00-8f92-a325c7029da5" />


## Outputs

The controller sends commands of the I2C bus to a Sparkfun 4-relay board.

<img width="208" height="130" alt="image" src="https://github.com/user-attachments/assets/648964b1-a472-430f-8f84-7cfe7fdf296d" />

The first two relays control SSRs that powers the main pump and the boost pump.  Here is a flow diagram for the main pump (the boost pump has the same flow).

<img width="926" height="110" alt="image" src="https://github.com/user-attachments/assets/f727c5eb-1aa8-4a5b-ae46-1cb9d862b80b" />

This is the double-pole SSR that is driven by Relay 1 and that gates the 230VAC to the main pump.

<img width="628" height="843" alt="image" src="https://github.com/user-attachments/assets/d4cd533a-ac89-49f9-adab-f4b98f71f079" />

and this is the pump.

<img width="681" height="1243" alt="image" src="https://github.com/user-attachments/assets/3c892732-deeb-4f47-a89e-0a446a0da3e5" />

This is the double-pole SSR that is driven by Relay 2 and that gates the 230VAC to the boost pump.

<img width="704" height="1011" alt="image" src="https://github.com/user-attachments/assets/386bbad6-04cf-41d2-8039-c68055d87b2c" />

and this is the boost pump.

<img width="675" height="1094" alt="image" src="https://github.com/user-attachments/assets/82cbc2a6-ad13-4333-8d17-a0ca268e02c7" />


- **Relay 3** — drives 12V to the control input of a single-pole SSR that feeds 120VAC to a 24VAC
  transformer.  This transformer is used to drive the diverter valve motor.  The SSR and the transformer are in the controller enclosure.

<img width="388" height="167" alt="image" src="https://github.com/user-attachments/assets/5bde03e8-8c10-4715-a6bb-a24ed30fe9bd" />

- **Relay 4** — selects diverter valve direction. When this relay is
  energized *and* the 24VAC transformer is on, the diverter valve motor
  runs in the direction to send water to the roof panels. When the
  relay is off and the transformer is on, the valve motor returns the
  diverter to pool mode.

The diverter valve is a motorized three-way valve. The 24VAC transformer
only needs to be on long enough to move the valve (typically under a
minute), and the controller enforces a five-minute hard timeout on the
transformer being energized.  This is the diverter valve:

<img width="621" height="417" alt="image" src="https://github.com/user-attachments/assets/c922df83-e237-478e-b210-10eea1608442" />


## Schematics

The controller is built around a SparkFun RedBoard, an Arduino Uno-compatible board based on the ATmega328P microcontroller. The RedBoard handles its own power regulation, USB-to-serial conversion, crystal oscillator, and reset circuitry — all visible in SparkFun's published schematic below:

<img width="978" height="740" alt="image" src="https://github.com/user-attachments/assets/3a03ee74-7f25-4c49-a868-32b4699ed28f" />

The pool pump controller's own schematic shows only what's unique to this project — the sensors, switches, optoisolator module, RC filter network, and the I²C connection to the off-board peripherals. The RedBoard's internal circuitry is not duplicated here.

<img width="1148" height="791" alt="image" src="https://github.com/user-attachments/assets/704f97a8-31e2-4392-8cee-6b635f670581" />

[Download the full-resolution PDF](https://github.com/robertbedichek/poolpumpcontrol/blob/main/PoolPumpControl_Schematic.pdf)


A few conventions worth knowing when reading the controller schematic:

- Dashed rectangles around components indicate logical groupings: the RC filter network (four 1 kΩ resistors and 100 nF capacitors), the pair of TMP36 sensors potted in epoxy for the pool, the ambient air sensor, the timer switch on the house wall, and the optoisolator module's I²C connection.

- Dashed rectangles along wires indicate external cable runs, with the length and cable type noted. The pool sensor wires run ~30 feet through non-metallic conduit; the pressure sensor is 6 feet away; the outside temperature sensor is 1 foot away in a conduit stub off the controller enclosure; the solar thermal request signal travels 150 feet over (mostly) Cat-5 pair to the separate solar thermal controller.

- The optoisolator module (U6) is represented as a black-box symbol with five labeled terminals (VCC, GND, IN+, IN-, OUT). The actual module is a small purchased PCB with screw terminals; its internal optoisolator chip and current-limiting resistor are not shown because they're not user-accessible and not relevant to the system-level wiring.

- Global labels (the arrow-shaped tags) on "Roof Request +" and "Roof Request -" represent the two wires of the 150-foot signal cable to the solar thermal controller. When that controller asserts +12V across this pair, the optoisolator's output goes low, signaling the Arduino to start a roof-heating cycle.

- The temperature sensor symbols (U2, U3, U4) are TMP36 analog temperature sensors in TO-92 packages. Pin 1 is +Vs (powered from +5V), pin 2 is Vout (passing through a 1 kΩ series resistor with a 100 nF capacitor to ground, forming a 1.6 kHz low-pass filter at each Arduino ADC input), and pin 3 is GND.

## Sparkfun 4-Relay board

<img width="1018" alt="image" src="https://github.com/user-attachments/assets/cdcddd2d-9091-441a-8b22-53b7c81f620b" />

## Display

A SparkFun 4×20 SerLCD on the I²C bus shows the current time, valve
position, operating mode, three temperatures, filter pressure, main
pump runtime, and time spent with the valve in roof position.

<img width="259" height="100" alt="image" src="https://github.com/user-attachments/assets/6d8bf6f0-7e05-4d00-b365-8dfdd3e21d20" />

The display is showing 9:17 in the morning, the Pool Pump on, Normal mode (not diagnostic mode), the pool temperature sensors are reporting 83.5F and 81.9F, the air temperature is 63.4F, the pressure is 13.6 PSI, the main pump has been running for 16 seconds and the boost pump is not running.

## Operating modes

The controller has six operating modes, accessible via the Select key:

- **Normal** — default operational mode; all control logic active.
- **Safe** — non-operational; useful for system inspection.
- **Main Pump test** — manual control of main pump via Plus/Minus.
- **Boost Pump test** — manual control of boost pump.
- **24VAC test** — manual control of the diverter valve transformer.
- **Diverter test** — manual control of valve direction.

A diagnostic mode timeout (10 minutes) automatically returns the
system to Normal mode if left in any diagnostic state.

## Safety features

- **Watchdog timer** — 8-second AVR hardware watchdog, reset every
  iteration of the main loop. If anything hangs the loop for more than
  8 seconds, the system reboots.
- **Overpressure cutoff** — main pump shuts off if filter pressure
  exceeds 23 PSI in pool mode or 25 PSI in roof mode.
- **Maximum runtime limits** — main pump cannot run continuously for
  more than 3 hours (or 2 hours in periodic-filter mode); boost pump
  cannot run more than 1 hour (45 minutes in periodic mode).
- **Drain-down enforcement** — main pump cannot restart for 5 minutes
  after the diverter valve has been in roof mode, allowing the rooftop
  piping to drain before pool water flow resumes.
- **Sensor range validation** — temperatures outside reasonable bounds
  (32–105 °F for pool water, 0–150 °F for outside air) are flagged as
  sensor failures and excluded from control logic.
- **Reset cause logging** — watchdog, brown-out, and power-on resets
  are detected via the MCUSR register at boot and emitted in the serial
  telemetry stream.
