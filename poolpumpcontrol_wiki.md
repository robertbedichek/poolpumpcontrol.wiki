# Pool Pump Control Wiki

The following is content for seven separate wiki pages. Each `# Page: <name>`
heading below corresponds to a separate wiki page on GitHub. Copy each section
to its respective page.

---

# Page: Home

This is the Pool Pump Control project — an Arduino-based controller that
manages a residential pool pump, boost pump, and a motorized diverter valve
that can redirect pool water through rooftop solar thermal panels for heating.

The system replaces the rudimentary mechanical timers and manual controls
typical of residential pool installations. It coordinates pump operation
with solar heating, runs scheduled daily filtering, enforces overpressure
and runtime safety limits, and emits live telemetry over USB serial to a
host computer for logging and remote visibility.

[Photo: front view of the controller enclosure, showing the LCD display,
red button, and four-key membrane keypad.]

The hardware is a SparkFun RedBoard (ATmega328P) in an enclosure mounted
near the pool equipment, driving a SparkFun Qwiic Quad Relay board that
in turn switches a pool pump contactor, a boost pump relay, a 24VAC
transformer SSR, and the diverter valve direction relay. A 4×20 SerLCD
displays operational status, and a host Mac mini reads the serial
telemetry stream for logging and analysis.

The controller code is in `poolpumpcontrol.ino` in this repository.
The Mac-side telemetry parser is `gobble_poolpumpcontrol.py`.

## Pages

- [System Description](system-description) — hardware and signal flow
- [Performance Monitoring](performance-monitoring) — telemetry format and logging
- [Bill of Materials](bill-of-materials) — parts list and vendors
- [Contemplated Improvements](contemplated-improvements) — planned work
- [Reflections](reflections) — what worked, what didn't
- [History](history) — how the system evolved

---

# Page: System Description

The system has three logical jobs: run the main pool pump on a schedule
and on demand, run a boost pump that supplies pressure to a pool-cleaning
system, and route pool water either back to the pool or up through
rooftop solar thermal panels.

## Signal flow

[Diagram: signal flow from sensors to Arduino to relays to loads.]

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

There is also a four-key membrane keypad on the controller enclosure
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

---

# Page: Performance Monitoring

The controller emits telemetry continuously over its USB serial connection.
A host Mac mini reads this stream via `gobble_poolpumpcontrol.py`, which
parses and logs the data, and (optionally) serves graphs for remote viewing.

[Screenshot: typical day's telemetry graph showing pressure, temperatures,
and pump state over 24 hours, with a link to the live graph site.]

## Telemetry format

Each telemetry line looks like:

```
2025-05-23 14:32:15  78.4  78.1  82.3 22.1   1   1   0   0    0
```

The fields, in order, are:

- **Date and time** in `YYYY-MM-DD HH:MM:SS` format
- **Pool Temperature 1** in °F (or `  -` if sensor failed)
- **Pool Temperature 2** in °F (or `  -`)
- **Outside Temperature** in °F (or `  -`)
- **Filter Pressure** in PSI
- **Main pump state** (1 = on, 0 = off)
- **Boost pump state**
- **Diverter request input** (1 = solar thermal controller is requesting roof mode)
- **Valve in roof position** (1 = sending water to roof, 0 = returning to pool)
- **Operating mode** (0 = Normal, others are diagnostic modes)

A header line is emitted every 20 records for readability:

```
# Date     Time      Pl1  Pl2  Out   PSI   Pmp Bst Req Roof Mode
```

Lines beginning with `#` are also used for alerts, configuration changes,
and pump/valve state-change explanations. For example:

```
# turn_main_pump_on(): 12345678
# Reset cause: Watchdog
# alert low memory: 350
```

## Emission strategy

Telemetry is emitted on a change-driven schedule rather than at fixed
intervals:

- Any temperature change exceeding 1.5 °F triggers a new line
- Any pressure change exceeding 0.5 PSI triggers a new line
- Any change in pump state, diverter request, or valve position triggers a line
- In normal operation, a heartbeat line is emitted every ~10 minutes
  even if nothing has changed
- In any diagnostic mode, the heartbeat rate increases to once per minute
- A serial command on the input causes immediate telemetry emission

This balances temporal resolution against log volume — interesting events
are captured at high resolution while quiescent periods are compressed.

## Host-side processing

The Mac mini side runs `gobble_poolpumpcontrol.py` continuously as a
launchd-managed daemon. It reads from the USB serial port, parses each
line, and writes to a log file. A separate process generates graphs from
the log file periodically and serves them via a web page.

A nightly cron job rotates the log file and retains the last several
days of history.

---

# Page: Bill of Materials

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

---

# Page: History

[Note: Rob — this is largely my best guess from code evidence and your
broader project history. Please rewrite with the actual story.]

## Origins

The pool pump control project began as a replacement for the basic
mechanical timer and on/off switch that originally controlled the pool
equipment. The mechanical timer was rigid (one fixed daily run period),
gave no visibility into pump runtime or pool conditions, and couldn't
coordinate with the rooftop solar thermal system.

## Solar thermal integration

A separate solar thermal controller had been installed to manage the
rooftop panels for pool heating. That controller decides — based on
roof temperature versus pool temperature — when heating is worthwhile,
and signals its decision via a single digital line. Integrating that
signal with pool pump control required a controller that could
coordinate three things at once: run the main pump when the solar
thermal controller asks, move the diverter valve to roof mode, and
make sure pressure stays within safe limits while pumping uphill.

## Migration to Arduino

The current controller was built around a SparkFun RedBoard with the
SparkFun Qwiic ecosystem (Quad Relay, SerLCD) for the
high-level peripherals, and conventional discrete components (contactor,
SSR, transformer) for the actual load switching.

## Reliability improvements

Over time, the firmware accumulated defensive coding patterns that
weren't in the early versions: a hardware watchdog timer, brown-out
reset detection, sensor range validation with EMA filtering, drain-down
enforcement to protect the roof piping, overpressure cutoffs at different
thresholds for pool vs roof mode, and trimmed-mean noise rejection on
the analog inputs.

The MCUSR-based reset cause detection in `setup()` was added after
observing occasional unexplained reboots — knowing whether a reboot
came from the watchdog vs a brown-out vs power-on helps diagnose
intermittent power or hang issues.

## Telemetry

The decision to log telemetry to a host Mac mini rather than store it
on the Arduino (which has very limited memory and no easy data offload)
was made early. The `gobble_poolpumpcontrol.py` parser script grew
over time to match telemetry-format additions in the Arduino firmware.

---

# Page: Reflections

## What worked well

**TaskScheduler.** Cooperative task scheduling fit this problem
naturally. The various concerns — reading sensors, watching the
diverter request, monitoring pump runtime, updating the LCD, processing
keys, emitting telemetry — each get their own task with appropriate
periodicity, and the scheduler keeps it all coordinated without
hand-rolled timing logic.

**The Qwiic ecosystem for high-level peripherals.** The Qwiic Quad
Relay and SerLCD both work via I²C with consistent SparkFun-provided
libraries. The "address devices by I²C address" pattern means the
relay outputs are accessed by symbolic names (`LV_RELAY_MAIN_PUMP_12V`,
etc.) rather than raw GPIO manipulation, which makes the control code
much more readable.

**Defensive coding.** The pattern of checking `quad_lv_relay != nullptr`
before every relay operation, range-validating sensor readings, and
emitting `# alert` messages when things look wrong has paid off. When
the I²C bus has hiccuped or a sensor has drifted out of range, the
system has degraded gracefully rather than catastrophically.

**Watchdog and reset-cause logging.** Knowing *whether* a reboot
happened, and *why*, is invaluable for diagnosing intermittent
problems. A silent reboot is a debugging nightmare; a logged one is
just an investigation.

**Change-driven telemetry.** Emitting telemetry only when something
notable changes (with a periodic heartbeat as a sanity check) keeps
the log readable and the file size manageable while preserving
high-resolution detail around events of interest.

## What was harder than expected

**State coordination.** The interaction between the diverter request,
the main pump, the boost pump, the timer switch, the manual red
button, and the periodic filter schedule has more cases than one
might expect. The current state machine works but the logic is
genuinely complex and would benefit from formal modeling.

**Time-of-day awareness without a real-time clock.** The current
system initializes time from the firmware build timestamp, which is
better than nothing but drifts and resets on each upload. The "filter
at noon" feature works correctly only if the time is set roughly
right. A battery-backed RTC would be a meaningful upgrade.

**Diagnostic mode UX.** The four-key menu system works but isn't
obvious. A future iteration with a better UI — perhaps a web interface
served from a network-connected microcontroller — would be more
accessible to anyone other than the original author.

## What might be done differently next time

The system would benefit from being rebuilt on a more capable platform
with networking, a real-time clock, and a proper UI — see
[Contemplated Improvements](contemplated-improvements).

---

# Page: Contemplated Improvements

## Software

- **Real-time clock.** Add a battery-backed DS1307 or DS3231 RTC on
  the I²C bus so the system retains time across reboots and power
  outages. The code already includes a placeholder comment about this.
- **Network connectivity.** A web-served UI for monitoring and control
  would dramatically improve operator awareness and remote diagnostics.
- **iPhone control.** Same concept as the solar tracker — an iOS-friendly
  interface for occasional manual override.
- **More sophisticated periodic filtering.** Currently a single daily
  run at noon. Could be extended to a configurable schedule, or
  responsive to pool conditions (e.g., longer runs after heavy use).

## Hardware

- **Input protection on analog pins.** The current solar tracker
  experience (damaged clamp diodes from transient events) suggests
  this controller's analog inputs should also have RC filter networks
  plus optional TVS clamps. The pool temperature sensor wire run in
  particular is long enough to pick up transients.
- **Custom PCB.** A board sized to the enclosure with the Arduino,
  filters, terminal blocks, and pull-ups integrated would clean up
  the current point-to-point wiring.
- **Industrial controller migration.** Long-term, this is a candidate
  for migration to a Controllino MINI (same ATmega328P, protected
  industrial I/O, DIN-rail mounting) or Arduino Opta. Either would
  fold the input protection, the enclosure, and the I/O conditioning
  into one purchased part.
- **240VAC input fusing.** Verify fusing is present and appropriately
  rated on the 240VAC feed.

## Documentation

- **Software documentation page** explaining the task structure, the
  state machine, and the safety features in more detail than this wiki.
- **Wiring diagram page** with the full schematic.
- **Operator guide page** explaining the diagnostic modes and what each
  is for, written for someone other than the author.

## Maintenance and operations

- **Sensor calibration verification** — schedule periodic checks of
  the temperature and pressure sensors against known references.
- **Backup parser** — a second instance of `gobble_poolpumpcontrol.py`
  on a different machine for redundancy.

