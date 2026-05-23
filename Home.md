This is the Pool Pump Control project — an Arduino-based controller that
manages a residential pool pump, boost pump, and a motorized diverter valve
that can redirect pool water through rooftop solar thermal panels for heating.

<img width="821" height="765" alt="image" src="https://github.com/user-attachments/assets/c62da69b-f382-48d6-ad9f-f699f0c74f34" />


The system replaces the rudimentary mechanical timers and manual controls
typical of residential pool installations. It coordinates pump operation
with solar heating, runs scheduled daily filtering, enforces overpressure
and runtime safety limits, and emits live telemetry over USB serial to a
host computer for logging and remote visibility.

[Photo: front view of the controller enclosure, showing the LCD display,
red button, and four-key membrane keypad.]

The hardware is a SparkFun RedBoard (ATmega328P) in an enclosure mounted
near the pool equipment, driving a SparkFun Qwiic Quad Relay board that
in turn switches a pool pump contactor, a boost pump relay, a 24VAC
transformer SSR, and the diverter valve direction relay. A 4×20 SerLCD
displays operational status, and a host Mac mini reads the serial
telemetry stream for logging and analysis.

The controller code is in `poolpumpcontrol.ino` in this repository.
The Mac-side telemetry parser is `gobble_poolpumpcontrol.py`.

## Pages

- [System Description](System-Description) — hardware and signal flow
- [Performance Monitoring](Performance-Monitoring) — telemetry format and logging
- [Bill of Materials](Bill-of-Materials) — parts list and vendors
- [Contemplated Improvements](Contemplated-Improvements) — planned work
- [Reflections](Reflections) — what worked, what didn't
- [History](History) — how the system evolved
