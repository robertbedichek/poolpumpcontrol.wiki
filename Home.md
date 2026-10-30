This is the Pool Pump Control project — an Arduino-based controller that
manages a residential pool pump, boost pump, and a motorized diverter valve
that can redirect pool water through rooftop solar thermal panels for heating.

<img width="821" height="765" alt="image" src="https://github.com/user-attachments/assets/c62da69b-f382-48d6-ad9f-f699f0c74f34" />


The system replaces the rudimentary mechanical timers and manual controls
typical of residential pool installations. It coordinates pump operation
with solar heating, runs scheduled daily filtering, enforces overpressure
and runtime safety limits, and emits live telemetry over USB serial to a
host computer for logging and remote visibility.



## Pages

- [ESP32 Controller](ESP32-Controller) — the current controller (since October 2026); pages below describe the Arduino version unless noted
- [System Description](System-Description) — hardware and signal flow
- [Performance Monitoring](Performance-Monitoring) — telemetry format and logging
- [Bill of Materials](Bill-of-Materials) — parts list and vendors
- [Contemplated Improvements](Contemplated-Improvements) — planned work
- [Reflections](Reflections) — what worked, what didn't
- [History](History) — how the system evolved
