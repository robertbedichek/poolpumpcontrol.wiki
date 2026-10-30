
## Origins

The pool pump control project began as a replacement for the basic
mechanical timer and on/off switch that originally controlled the pool
equipment. The mechanical timers were rigid (one fixed daily run period),
gave no visibility into pump runtime or pool conditions, and couldn't
coordinate with the rooftop solar thermal system.

My first improvement was to replace the boost pump timer with a mechanical
relay (with a 12VDC coil).  The relay coil was driven by two sources.  One
was a mechanical timer switch that one could twist to set the approximate number
of minutes the boost pump should run.  The second source was a Mac Mini running
a cron job that would turn on the boost pump every day for 30-60 minutes around noon.
It was important with this setup that the mechanical timer for the main pool pump
was also set to run around noon as it was important to only run the boost pump
when the main pump was running.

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

## Migration to ESP32 (October 2026)

The Arduino's link to the house, USB serial over the CAT5 run to a logger on homecontrol, was
the weak point. In October 2026 the RedBoard, LCD, keys and Qwiic relay board were replaced by a
Waveshare ESP32-S3-POE-ETH-8DI-8DO with a Waveshare Modbus analog input module: PoE over the same
CAT5, isolated I/O, a battery-backed RTC, firmware updates over Ethernet, and telemetry sent
straight to bedichek.org. See [ESP32 Controller](ESP32-Controller).

## Reliability improvements

Before using double-pole SSRs to switch the 230VAC to the pumps, I used
mechanical relays.  However, the controller would sometimes reset when
these relays switched.  I tried mitigating with bypass capacitors, freewheeling
diodes, etc., but these didn't work.  Switching to SSRs meant that I had to be
able to fit heat sinks into the utility boxes that used to house the mechanical
timer.

Over time, the firmware accumulated defensive coding patterns that
weren't in the early versions: a hardware watchdog timer, brown-out
reset detection, sensor range validation with EMA filtering, drain-down
enforcement to protect the roof piping, overpressure cutoffs at different
thresholds for pool vs roof mode, and trimmed-mean noise rejection on
the analog inputs.

The MCUSR-based reset cause detection in `setup()` was added after
observing occasional unexplained reboots (even after switching from mechanical
relays for the 230VAC switching to SSRs) — knowing whether a reboot
came from the watchdog vs a brown-out vs power-on I hope will help diagnose
intermittent power or hang issues.


