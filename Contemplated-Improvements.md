## Software


- **iPhone control.** Currently to change modes, I must log into
  the Mac Mini, stop the gobble script, start the Arduino IDE, and
  issue commands via the USB-serial link.  This causes a reset of
  the Arduino and depends on network access to the Mac Mini.  Better
  would be to have more sophistication in the gobble script to allow
  it to pass commands to the Arduino (and thus avoid having to stop
  the script and reset the Arduino).  This service could be exported
  outside our home so that I could connect via iPhone while away
  from computers, VPN, etc.

## Hardware

- **Input protection on remote timer switch pin.** The timer switch
  is a simple dry-contact type, but the run is long and could have
  coupled noise.  The wire pair that runs to the switch carries the
  controller ground and an Arduino digital input.  Better would be
  to put an opto-isolator in the path.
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
- **Operator guide page** explaining the diagnostic modes and what each
  is for, written for someone other than the author.

## Maintenance and operations

- **Sensor calibration verification** — schedule periodic checks of
  the temperature and pressure sensors against known references.
- **Backup parser** — a second instance of `gobble_poolpumpcontrol.py`
  on a different machine for redundancy.
