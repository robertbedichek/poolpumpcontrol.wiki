The system has three logical jobs: run the main pool pump on a schedule
and on demand, run a boost pump that supplies pressure to a pool-cleaning
system, and route pool water either back to the pool or up through
rooftop solar thermal panels.

## Signal flow

[Diagram: signal flow from sensors to Arduino to relays to loads.]

<img alt="CF530F0C-A528-4818-BBDD-94C20AEAE93C_1_201_a" src="https://github.com/user-attachments/assets/b67f73f1-106c-44a7-87f7-0bd11e385c6d"/>


## Inputs

The controller has four analog inputs and three digital inputs:

- **Pool Temperature 1 (A0)** — an LM36 temperature sensor immersed in
  the pool water about a foot deep under the diving board. Output is
  0–5VDC, calibrated to give 10 mV per °C above a 500 mV reference at 0°C.
- **Pool Temperature 2 (A1)** — a second LM36 in the same probe assembly,
  for redundancy. The control logic averages the two when both are valid,
  uses just one if the other reads out of range, and reports both as
  failed if both go out of range.
- **Pressure (A2)** — a 0–5VDC pressure sensor mounted on top of the
  filter canister. Calibrated empirically. Used both to detect overpressure
  conditions and to confirm the main pump is actually moving water before
  enabling the boost pump.
- **Outside Temperature (A3)** — a third LM36 sensing ambient air near
  the pool equipment, mostly used for telemetry and reference.
- **Diverter Request (D5)** — a digital input driven by an optoisolator
  from the separate solar thermal controller. When this input goes low,
  the solar thermal controller is requesting that pool water be routed
  through the roof panels for heating.
- **Red Button (D7)** — a momentary-contact pushbutton on the controller
  enclosure. Pressing it toggles the main pump on or off, subject to
  drain-down timing.
- **Timer Switch (D8)** — a mechanical timer switch mounted on the
  outside of the house, used to schedule pool-cleaner runs. While the
  timer switch is closed, the main pump runs and the boost pump runs
  whenever pressure indicates the main pump has primed.

There is also four keys on the controller enclosure
(Select, Enter, Plus, Minus) used for entering diagnostic modes and
adjusting time. The Select key cycles through operating modes (Normal,
Safe, Main Pump test, Boost Pump test, 24VAC test, Diverter test).

## Outputs

All loads are switched through a SparkFun Qwiic Quad Relay board over
I²C. The four relays drive:

- **Relay 1** — energizes the coil of a 240VAC contactor that powers
  the main pool pump.
- **Relay 2** — energizes the relay that powers the boost pump.
- **Relay 3** — switches power to the SSR that energizes the 24VAC
  transformer used to drive the diverter valve motor.
- **Relay 4** — selects diverter valve direction. When this relay is
  energized *and* the 24VAC transformer is on, the diverter valve motor
  runs in the direction to send water to the roof panels. When the
  relay is off and the transformer is on, the valve motor returns the
  diverter to pool mode.

The diverter valve is a motorized three-way valve. The 24VAC transformer
only needs to be on long enough to move the valve (typically under a
minute), and the controller enforces a five-minute hard timeout on the
transformer being energized.

Here is the schematic of the Sparkfun Redboard that is at the heart of the controller.

<img width="978" height="740" alt="image" src="https://github.com/user-attachments/assets/3a03ee74-7f25-4c49-a868-32b4699ed28f" />

This schematic shows how the Redboard is connected to the four key switches, the timer switch, temperature and pressure sensors, etc.

<img width="1148" height="791" alt="image" src="https://github.com/user-attachments/assets/704f97a8-31e2-4392-8cee-6b635f670581" />

[PDF](https://github.com/robertbedichek/poolpumpcontrol/blob/main/PoolPumpControl_Schematic.pdf)
## Display

A SparkFun 4×20 SerLCD on the I²C bus shows the current time, valve
position, operating mode, three temperatures, filter pressure, main
pump runtime, and time spent with the valve in roof position.

[Photo: close-up of LCD showing typical operational display.]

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
