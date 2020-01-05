The (topside) schematic/pinout for the existing serial port (the mod board hijacks the optocoupler connections):
![UART Pinout](https://cdn.hackaday.io/images/5605181570455859567.png)

You can use any USB to UART adapter to connect to this port. Note MCU TX will connect to the RX port of your UART adapter and MCU RX to the TX port of the adapter. You can use something like [this](https://uk.rs-online.com/web/p/type-b-usb-connectors/1246393/) along with a USB to UART adapter to provide a convenient external USB connection. 