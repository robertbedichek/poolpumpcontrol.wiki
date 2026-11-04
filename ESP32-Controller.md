From November 2026 the pool controller is a **Waveshare ESP32-S3-POE-ETH-8DI-8RO** at 192.168.1.5 (it replaces the 8DO that ran from October 29, now a spare at .7, firmware commit 391f587), a
industrial board instead of the SparkFun RedBoard (Arduino). The control logic is the Arduino's,
with the changes listed below. The code is `poolcontrol_esp32/poolcontrol_esp32.ino` on the
`esp32` branch.

## Why

The Arduino worked, but its link to the rest of the house was unreliable: telemetry went over
USB serial, extended over the CAT5 run to the data closet, to a logger script on homecontrol.
The new board has wired Ethernet with PoE, an RTC, isolated inputs and outputs, and sends its
telemetry straight to bedichek.org.

## Hardware

| Part | Role |
|---|---|
| Waveshare ESP32-S3-POE-ETH-8DI-8RO | Controller: ESP32-S3, Ethernet with PoE (powered from the data closet PoE switch over the existing CAT5), 8 optically isolated inputs, 8 SPDT relays, PCF85063 RTC, isolated RS485 |
| Waveshare Modbus RTU Analog Input 8CH | Reads the four 0-5 V sensors over RS485 (Modbus address 1, 9600 baud) |
| Existing 5 V buck converter | Powers the sensors |
| Existing 12 V supply | Powers the SSR inputs and the analog module |

The LCD, the four maintenance keys, the red button and the Qwiic quad relay board are gone.

## Wiring

| Terminal | Connection |
|---|---|
| Relay 1 | Main pump SSR: COM to 12 V negative, NO to SSR -, SSR + on +12 V |
| Relay 2 | Boost pump SSR, same way |
| Relay 3 | Diverter valve 24 VAC transformer SSR, same way |
| Relay 5 | Diverter direction: COM from the 24 VAC transformer, NO to the roof leg, NC to the pool leg |
| DI1 | Mechanical timer switch (dry contact) |
| DI2 | Solarthermal's pool-heat request (12 VDC when asserted) |
| DGND (not COM) | Only the timer switch and the solarthermal pair, kept isolated from the box's other grounds |
| Analog CH1, CH2 | Pool temperature LM36s |
| Analog CH3 | Filter pressure sensor |
| Analog CH4 | Outside temperature LM36 |

DGND is deliberately left off the box's common ground. The solarthermal request comes
over more than 100 feet of wire from another part of the house; with the inputs' optical
isolation, that run never shares a ground with the pool box. While it was tied to the common
ground, the request input followed the timer switch and flickered.

## Behavior

- **Timer switch**: turns the main pump on immediately, regardless of anything else. The boost
  pump starts as soon as there is pressure. When the switch turns off, the pumps keep running only
  if something else wants them.
- **Boost pump**: never runs more than 10 seconds below 5 psi, in any mode.
- **Daily filtering** at noon, **overpressure** cutoffs (23 psi pool, 25 psi roof), the 10-hour
  main pump limit, and the 5-minute drain-down are as before, except that the timer switch
  overrides them.
- **Clock**: set from NTP, kept in the battery-backed RTC, which sets the clock at power-up.
- A long-standing bug was fixed: a missing `()` meant the controller never stopped the main pump
  for lack of requests; it ran until a time limit.

## Telemetry

The same line format as before, sent when something changes and otherwise every 10 minutes,
over HTTPS to bedichek.org, which appends it to
[poolpumpcontrol.txt](https://bedichek.org/home/poolpumpcontrol.txt) and sends alerts to Pushover.
The gobble logger on homecontrol is retired.

## Operating it

Everything is done over the network with the `poolctl` script in the repository:

```
poolctl status                  # current state as JSON, including raw sensor millivolts
poolctl log -f                  # follow the log
poolctl update                  # build and load new firmware over Ethernet
poolctl mode pump|boost|24vac|diverter, then + or -   # test modes (back to Normal after 10 min)
poolctl mode normal
poolctl button                  # what the red button did
poolctl upload on|off           # telemetry to bedichek.org
```

The controller is at 192.168.1.7 (`poolpumpcontrol`, fixed in the firmware). New firmware must run for
a minute and answer over the network before it is marked good; if it doesn't, the board goes back to
the previous version on its own.
