### USB connectivity

Whenever commanded using `usb on` at the UART interface, the microcontroller will enable its USB port and present itself to a USB host as a USB CDC serial device. Opening this device with the associated `cobs_to_shm` utility will result in a logging and soft-realtime processing capability as documented in that repository. If the host does not connect after 2 minutes, the microcontroller will disable the USB port to save power.
