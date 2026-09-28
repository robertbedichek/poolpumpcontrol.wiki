## Operating modes

The controller code is in `poolpumpcontrol.ino` in this repository.  Here we give a brief overview of this code, but best to read the code to learn more. The controller has five operating modes, accessible via the Select key:

- **Normal** — default operational mode; all control logic active.
- **Main Pump test** — manual control of main pump via Plus/Minus.
- **Boost Pump test** — manual control of boost pump.
- **24VAC test** — manual control of the diverter valve transformer.
- **Diverter test** — manual control of valve direction.

A diagnostic mode timeout (10 minutes) automatically returns the
system to Normal mode if left in any diagnostic state.

The diagnostic modes drive their outputs unconditionally: the
overpressure cutoff and runtime limits below apply only in Normal mode.
This is deliberate, so that a failed sensor (the pressure sensor, for
example) cannot prevent exercising the pumps and valve.

## Safety features

- **Watchdog timer** — 8-second AVR hardware watchdog, reset every
  iteration of the main loop. If anything hangs the loop for more than
  8 seconds, the system reboots.
- **Overpressure cutoff** — main pump shuts off if filter pressure
  exceeds 23 PSI in pool mode or 25 PSI in roof mode.
- **Maximum runtime limits** — main pump cannot run continuously for
  more than 10 hours (or 2 hours in periodic-filter mode); boost pump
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
