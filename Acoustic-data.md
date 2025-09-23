The hydrophone is connected to a preamp with 26.44 dB of gain. The output of the preamp drives a 24-bit delta-sigma ADC, which, in this operating mode, has an effective SNR of 108 dB. In order to reduce power consumption and improve SD card lifetime, these samples are dithered by adding a triangular PDF dither function, prior to truncation to 16 bits of precision. This is a well-established audio technique that whitens the quantization noise, allowing subsequent FFT based processing to recover the extra few bits of resolution, and see tones that would otherwise be below the quantization noise floor.

By default, the most significant 16 of the 24 bits are kept by the dithering and truncation, preserving the full-scale range of the ADC, but a "preshift gain" knob can be used to move the kept 16 bits of dynamic range down by one or several bits, giving 6 dB of additional gain per bit, at the expense of increased risk of clipping.

## Data logged on DAQ microcontroller

The SCARI DAQ performs low-power writes to an attached SD card when commanded. The data is recorded to `.wav` files, with header padding to preserve alignment of the recorded data with the card's erase cycle size, minimizing power consumption and maximizing card lifetime. Secondary functionality allows computation of spectrograms in real time, which are sent in a compact representation via UART, and transmission of raw sample values in near real time via USB to a Linux SBC.

### Data layout

For each logging session, the DAQ firmware will create a numbered directory, and then write timestamped files within it. Each file except the last one within a session will be the maximum size (4 GB, minus one cluster size) allowed by the .wav file format. There will be no gaps between the files as long as the firmware is able to close the last file, create the next file, and write its .wav header within the available time (a function of sample rate, SD card quality, and condition of the filesystem).

### Fault handling

The file currently being written has a `.tmp` extension, rather than a `.wav` extension, and is always the maximum permissible size (i.e. approximately 4 GB). When closing the file, it is renamed to have a .wav extension, and the most up-to-date notion of its absolute start time is used to generate the filename. If it is the final file in the logging session, it is truncated to its filled amount.

If, upon powerup, the firmware notices that the most recent directory still contains a file with a `.tmp` extension, then its actual filled state is estimated from the `.wav` header, and it is truncated to that size and renamed. Since the `.wav` header is only updated once every few seconds, this will typically result in a loss of the last few seconds of recorded data upon powerup, after an abrupt poweroff.

The set of numbered directories increments from `000000` to `999999` and, unless data has been deleted from the card, it will then fail to continue to log data, although the firmware will continue to perform other processing and passthrough tasks.

### Additional notes

Note that this copy of the data, stored on the acoustic DAQ microSD card, cannot be retrieved by the Linux SBC. Recovery of data recorded to the microSD card on the acoustic DAQ is only possible by opening of the enclosure. If logging of raw data is enabled on the Linux SBC, it and any derived results can be exfiltrated via the SBC's Wi-Fi connection.

