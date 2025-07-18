The scari DAQ contains a microSD card slot. Acoustic data can be saved directly to this card in .wav format.

### Acoustic DAQ microSD card

Format an SD card using the official tool from sdcard.org, which is careful to align the FAT filesystem clusters to the physical erase cycle size of the card. Subsequent formatting can use other tools. Cards smaller than 64 GB are not recommended. For cards smaller than 64 GB, the formatter tool will choose FAT32 rather than exFAT, which would result in some operations taking prohibitively long. If this is the case, reformat the card using the mechanism built into your operating system.

### Raspberry Pi

The SD card comes preformatted with the latest headless 64-bit Raspberry Pi OS Lite image, and the necessary software to get acoustic data from the DAQ into any downstream soft-realtime DSP software. This software may be able to be used on other operating systems. For flashing a new card, please see [Linux SBC](https://github.com/appliedoceansciences/borealis/wiki/Linux-SBC).