## Telemetry

The decision to log telemetry worked out very well.  I can often spot problems
from the  [graphs](https://bedichek.org/home), but sometimes I have to look
at the events that aren't graphed, but are present in the 
[log file](https://bedichek.org/home/poolpumpcontrol.txt). The `gobble_poolpumpcontrol.py` parser script grew
over time to match telemetry-format additions in the Arduino firmware.

The controller emits telemetry continuously over its USB serial connection.
A host Mac mini reads this stream via `gobble_poolpumpcontrol.py`, which
parses and logs the data, and pushes this data to a "droplet" (virtual machine)
hosted by DigitalOcean that serves [graphs](https://bedichek.org/home).  

This is a sample
graph (note: the gobble script was not running for several hours on May 20th, thus the straight
lines on that day).

<img width="1235" height="641" alt="image" src="https://github.com/user-attachments/assets/1098f050-6bbe-4b7b-9fc7-19d0167df822" />

## Telemetry format

Sample telemetry

```
# Date     Time      Pl1  Pl2  Out   PSI   Pmp Bst Req Roof Mode Boot
2026-05-22 09:15:03  83.7 82.0 64.3  0.1   0   0   0   0    0    P
# press of red button
# turn_main_pump_on(): 144230103
2026-05-22 09:16:57  83.8 82.1 63.5  0.0   1   0   0   0    0    P
2026-05-22 09:17:03  83.4 82.1 63.4  2.6   1   0   0   0    0    P
2026-05-22 09:17:04  83.5 81.9 63.4  6.5   1   0   0   0    0    P
2026-05-22 09:17:05  83.7 82.0 63.4 12.0   1   0   0   0    0    P
2026-05-22 09:17:07  83.6 82.0 63.4 13.7   1   0   0   0    0    P
2026-05-22 09:17:09  83.5 81.9 63.4 12.9   1   0   0   0    0    P
2026-05-22 09:17:11  83.4 81.9 63.4 13.5   1   0   0   0    0    P
# turn_main_pump_off(): red button off-time: 144264854
```

The fields of the data lines are:

- **Date and time** in `YYYY-MM-DD HH:MM:SS` format
- **Pool Temperature 1** in °F (or `  -` if sensor failed)
- **Pool Temperature 2** in °F (or `  -`)
- **Outside Temperature** in °F (or `  -`)
- **Filter Pressure** in PSI
- **Main pump state** (1 = on, 0 = off)
- **Boost pump state**
- **Diverter request input** (1 = solar thermal controller is requesting roof mode)
- **Valve in roof position** (1 = sending water to roof, 0 = returning to pool)
- **Operating mode** (0 = Normal, 1 = Main Pump test, 2 = Boost Pump test,
  3 = 24VAC test, 4 = Diverter test)
- **Cause of last reboot**
-- **W** Watchdog timer fired (no progress for eight seconds)
-- **B** Brownout (low Vcc voltage)
-- **X** External reset pushed
-- **P** Power-on

A header line is emitted every 20 records for readability and for the Javascript plotting code to know which positions each field is in:

```
# Date     Time      Pl1  Pl2  Out   PSI   Pmp Bst Req Roof Mode Boot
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

## Host-side processing, telemetry history, and alert notification

The Mac mini side runs `gobble_poolpumpcontrol.py` continuously as a
launchd-managed daemon. It reads from the USB serial port, parses each
line, and writes to a log file. A separate process generates graphs from
the log file periodically and serves them via a web page.

If the gobble script detects a comment line with the word "alert", it forwards this
to a [PushOver](https://pushover.net/) notification.  I get these on my iPhone
and they are very helpful.  Here is an example (with a lot of rebooting due to 
software updates).

<img width="178" height="367" alt="image" src="https://github.com/user-attachments/assets/dd3eb478-0025-457e-877c-fab75e720b8b" />


A nightly cron job running on the DigitalOcean droplet rotates the log file and retains the old files.  There is currently
no trimming of the history, so one can look back to the performance over any period when the system was running.
