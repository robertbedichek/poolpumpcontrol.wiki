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
