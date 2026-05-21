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
