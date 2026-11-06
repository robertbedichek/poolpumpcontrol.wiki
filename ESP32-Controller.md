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
| DI2 | Unused since 2026-11-05 (was solarthermal's 12 V pool-heat request; that now comes over the network) |
| DGND (not COM) | Only the timer switch, kept isolated from the box's other grounds |
| Analog CH1, CH2 | Pool temperature LM36s |
| Analog CH3 | Filter pressure sensor |
| Analog CH4 | Outside temperature LM36 |

DGND is deliberately left off the box's common ground. While it was tied to the common ground, the
old wired solarthermal request on DI2 followed the timer switch and flickered.

## Pool-heat request from solarthermal

Since 2026-11-05 solarthermal (192.168.1.9) asks for roof water over the network instead of the
100-foot 12 V pair to DI2, which never worked on this board. It sends `POST /solar` with `on` or
`off` every 30 seconds, and at once when its wish changes, with a token the two controllers share
(`~/.config/solar-pool-link/peer_token`, compiled into both by `poolctl` and `stctl`).

- An `on` holds for **90 seconds**. If the renewals stop (network down, solarthermal resetting),
  the request lapses, the log says `# alert pool-heat request from solarthermal lapsed`, and the
  usual drain-down follows, as when the wire went low.
- Each reply says what the pool is doing, e.g.
  `accepted=1 request=1 mode=normal valve=roof valve_power=1 main_pump=1 boost_pump=0 psi=12.3`.
  `accepted=0` means a diag mode; the request is still recorded and acted on back in Normal.
- solarthermal logs each change in the reply. In normal operation, if three minutes after asking
  the pool doesn't show the diverter at roof and the main pump on, it drops the request, alerts
  (`# alert pool not heating`) and leaves pool heating off for the rest of the day.
- Test mode `poolctl mode solartest`: the request moves the diverter (to roof while it is on,
  straight back to pool when it ends) and never touches the pumps.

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
poolctl mode solartest          # solarthermal's request moves the diverter only
poolctl mode normal
poolctl button                  # what the red button did
poolctl upload on|off           # telemetry to bedichek.org
```

The controller is at 192.168.1.5 (`poolpumpcontrol`, fixed in the firmware). New firmware must run for
a minute and answer over the network before it is marked good; if it doesn't, the board goes back to
the previous version on its own.
