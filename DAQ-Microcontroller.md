The DAQ microcontroller on the endcap assembly receives the sample data stream from the ADC, and performs low-power writes to an attached SD card. The data is recorded to `.wav` files, with header padding to preserve alignment of the recorded data with the card's erase cycle size, minimizing power consumption and maximizing card lifetime. Secondary functionality allows computation of spectrograms in real time, which are sent in a compact representation via UART, and transmission of raw sample values in near real time via USB to a Linux SBC.

### Flashing

The DAQ microcontroller can be placed into bootloader mode in one of several ways:

- Pressing the physical reset button on the endcap PCB twice within an 0.5 second period

- Issuing a `flash` command via the UART 

- Opening the USB CDC device, setting its logical baud rate to 1200, and closing it again, such as with `stty hupcl speed 1200 < /dev/ttyACM0`

On headless Linux, you may have to then manually mount the fake USB mass storage device exposed by the bootloader.

Once the bootloader is running, flash the compiled firmware by running the following command, assuming the [uf2conf.py](https://github.com/microsoft/uf2/) repository has been cloned at the given path: `~/Downloads/uf2/utils/uf2conv.py -b 0x4000 scari.bin`

### USB connectivity

Whenever commanded using `usb on` at the UART interface, the microcontroller will enable its USB port and present itself to a USB host as a USB CDC serial device. Opening this device with the associated `cobs_to_shm` utility will result in a logging and soft-realtime processing capability as documented in that repository. If the host does not connect after 2 minutes, the microcontroller will disable the USB port to save power.
