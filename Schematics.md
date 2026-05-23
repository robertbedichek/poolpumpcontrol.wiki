
## Schematics

The controller is built around a SparkFun RedBoard, an Arduino Uno-compatible board based on the ATmega328P microcontroller. The RedBoard handles its own power regulation, USB-to-serial conversion, crystal oscillator, and reset circuitry — all visible in SparkFun's published schematic below:

<img width="978" height="740" alt="image" src="https://github.com/user-attachments/assets/3a03ee74-7f25-4c49-a868-32b4699ed28f" />

The pool pump controller's own schematic shows only what's unique to this project — the sensors, switches, optoisolator module, RC filter network, and the I²C connection to the off-board peripherals. The RedBoard's internal circuitry is not duplicated here.

<img width="1148" height="791" alt="image" src="https://github.com/user-attachments/assets/704f97a8-31e2-4392-8cee-6b635f670581" />

[Download the full-resolution PDF](https://github.com/robertbedichek/poolpumpcontrol/blob/main/PoolPumpControl_Schematic.pdf)


A few conventions worth knowing when reading the controller schematic:

- Dashed rectangles around components indicate logical groupings: the RC filter network (four 1 kΩ resistors and 100 nF capacitors), the pair of TMP36 sensors potted in epoxy for the pool, the ambient air sensor, the timer switch on the house wall, and the optoisolator module's I²C connection.

- Dashed rectangles along wires indicate external cable runs, with the length and cable type noted. The pool sensor wires run ~30 feet through non-metallic conduit; the pressure sensor is 6 feet away; the outside temperature sensor is 1 foot away in a conduit stub off the controller enclosure; the solar thermal request signal travels 150 feet over (mostly) Cat-5 pair to the separate solar thermal controller.

- The optoisolator module (U6) is represented as a black-box symbol with five labeled terminals (VCC, GND, IN+, IN-, OUT). The actual module is a small purchased PCB with screw terminals; its internal optoisolator chip and current-limiting resistor are not shown because they're not user-accessible and not relevant to the system-level wiring.

- Global labels (the arrow-shaped tags) on "Roof Request +" and "Roof Request -" represent the two wires of the 150-foot signal cable to the solar thermal controller. When that controller asserts +12V across this pair, the optoisolator's output goes low, signaling the Arduino to start a roof-heating cycle.

- The temperature sensor symbols (U2, U3, U4) are TMP36 analog temperature sensors in TO-92 packages. Pin 1 is +Vs (powered from +5V), pin 2 is Vout (passing through a 1 kΩ series resistor with a 100 nF capacitor to ground, forming a 1.6 kHz low-pass filter at each Arduino ADC input), and pin 3 is GND.


## Sparkfun 4-Relay board

This board communicates with the Redboard via I<sup>2</sup>C using the Qwiic system (small four-pin connectors and cables between modules).

<img width="1018" alt="image" src="https://github.com/user-attachments/assets/cdcddd2d-9091-441a-8b22-53b7c81f620b" />

