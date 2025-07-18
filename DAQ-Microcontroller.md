The DAQ microcontroller on the endcap assembly receives the sample data stream from the ADC, and performs low-power writes to an attached SD card. The data is recorded to `.wav` files, with header padding to preserve alignment of the recorded data with the card's erase cycle size, minimizing power consumption and maximizing card lifetime. Secondary functionality allows computation of spectrograms in real time, which are sent in a compact representation via UART, and transmission of raw sample values in near real time via USB to a Linux SBC.

### Logged data

For each logging session, the firmware will create a numbered directory, and then write timestamped files within it. Each file except the last one within a session will be the maximum size (4 GB, minus one cluster size) allowed by the .wav file format, and there will be no gaps between the files as long as the firmware is able to close the last file, create the next file, and write its .wav header within the available time (a function of sample rate, SD card quality, and condition of the filesystem).

The file currently being written has a `.tmp` extension, rather than a `.wav` extension, and is always the maximum permissible size (i.e. approximately 4 GB). When closing the file, it is renamed to have a .wav extension, and the most up-to-date notion of its absolute start time is used to generate the filename. If it is the final file in the logging session, it is truncated to its filled amount.

If, upon powerup, the firmware notices that the most recent directory still contains a file with a `.tmp` extension, then its actual filled state is estimated from the `.wav` header, and it is truncated to that size and renamed. Since the `.wav` header is only updated once every few seconds, this will typically result in a loss of the last few seconds of recorded data upon powerup, after an abrupt poweroff.

The set of numbered directories increments from `000000` to `999999` and, unless data has been deleted from the card, it will then fail to continue to log data, although the firmware will continue to perform other processing and passthrough tasks.

Note that this copy of the data, stored on the acoustic DAQ microSD card, cannot be retrieved by the Linux SBC. Recovery of data recorded to the microSD card on the acoustic DAQ is only possible by opening of the enclosure. If logging of raw data is enabled on the Linux SBC, it and any derived results can be exfiltrated via the SBC's Wi-Fi connection.

### Flashing

The DAQ microcontroller can be placed into bootloader mode in one of several ways:

- Pressing the physical reset button on the endcap PCB twice within an 0.5 second period

- Issuing a `flash` command via the UART 

- Opening the USB CDC device, setting its logical baud rate to 1200, and closing it again, such as with `stty hupcl speed 1200 < /dev/ttyACM0`

On headless Linux, you may have to then manually mount the fake USB mass storage device exposed by the bootloader.

Once the bootloader is running, flash the compiled firmware by running the following command, assuming the [uf2conf.py](https://github.com/microsoft/uf2/) repository has been cloned at the given path: `~/Downloads/uf2/utils/uf2conv.py -b 0x4000 scari.bin`

### USB connectivity

Whenever commanded using `usb on` at the UART interface, the microcontroller will enable its USB port and present itself to a USB host as a USB CDC serial device. Opening this device with the associated `cobs_to_shm` utility will result in a logging and soft-realtime processing capability as documented in that repository. If the host does not connect after 2 minutes, the microcontroller will disable the USB port to save power.
