
#### Short description (140 characters)

ESP32-C3 development board: 8 relays, 8 ground-switched 12V inputs, 3-channel voltage monitoring, Wi-Fi and isolated CAN for maker projects.

#### What is it?

The ESP32-C3 Relay Development Board is a ready-to-program platform for prototyping embedded control and monitoring projects. It brings eight JYT78F automotive relay outputs, eight 12 V inputs that are activated by switching them to GND, three INA3221 voltage-monitoring channels, Wi-Fi, and an isolated CAN interface together on one board. An external OLED display can be connected for local status information, but it is not included with the board.

The board measures 272 x 98 x 20 mm. Relay power traces are 4 mm wide and use vias to connect copper on both sides of the PCB. The board's design current limits are up to 5 A for the relay circuits and up to 3 A for the INA3221-monitored circuit.

#### Key components

- **ESP32-C3-WROOM-02:** Main microcontroller and Wi-Fi module.
- **MCP23017-E/SS:** I/O expander used for the relay outputs and digital inputs.
- **TBD62083AFG:** Relay driver.
- **INA3221A1IRGVR:** Three-channel voltage/current monitor; the firmware reads and reports the three voltage channels.
- **JYT78F-S-DC12V-A:** 12 V automotive relays.
- **Isolated CAN interface:** Connects the board to other CAN-based equipment.
- **OLED display (not included):** An optional SSD1306-compatible I2C module can provide local status information.

#### Why did you make it?

I made this board to give developers a practical starting point for embedded control projects. It combines relay switching, digital inputs, voltage monitoring, and wired and wireless communication, so you can focus on developing your application instead of building each hardware block from scratch.

#### What makes it special?

- **Multiple ways to control it:** Use the ESP32-C3 firmware, the browser-based GUI, or CAN commands to control the relays and check input states.
- **Monitoring built in:** Read three INA3221 voltage channels through the GUI or an optional OLED display.
- **Connected and adaptable:** Wi-Fi provides a local web interface with access-point fallback. The galvanically isolated CAN interface lets the board communicate with other CAN-based equipment.
- **A modifiable starting point:** The ESP-IDF project includes relay control, status reporting, and CAN communication that you can adapt for your own project.
- **Designed for practical prototyping:** Eight JYT78F automotive relays provide the switched outputs, with 4 mm relay traces and vias connecting both PCB sides.

For DC inductive loads such as motors or solenoids, install a correctly rated flyback diode across each load and observe its polarity. The diode is external to the relay contacts. The stated current limits are design targets, not a safety certification; verify the relays, current-sense components, connectors, wiring, and temperatures for your specific application.

This is a development board for prototyping and experimentation, not a certified finished product or safety device. It is not CE marked and has not been certified to other regulatory or safety standards. You are responsible for confirming its suitability, following its ratings, and providing required fuses and other protections. Use, modification, and integration are at your own risk. To the extent permitted by applicable law, I accept no responsibility for damage or loss resulting from use or misuse of the board.
