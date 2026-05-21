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
