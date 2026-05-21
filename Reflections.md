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
[Contemplated Improvements](Contemplated-Improvements).
