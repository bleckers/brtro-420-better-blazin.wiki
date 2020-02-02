The (topside) schematic/pinout for the existing serial port (the mod board hijacks these optocoupler connections to perform all serial operations):
![UART Pinout](https://cdn.hackaday.io/images/5605181570455859567.png)

The pinout orientation above is the same as the below image (pin 1 is bottom right pin on the 10 pin port).
![Picture of Port](https://cdn.hackaday.io/images/3162461561382615490.jpg)

You can use any USB to UART adapter (which has a 5V supply line) to connect to this port. Note MCU TX will connect to the RX port of your UART adapter and MCU RX to the TX port of the adapter. Be sure to connect the 5V supply (not 3.3V) to the 5V pin.

You can install something like [this](https://uk.rs-online.com/web/p/type-b-usb-connectors/1246393/) along with a USB to UART adapter to provide a convenient external USB connection. 