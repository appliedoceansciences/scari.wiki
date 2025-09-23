## Opening for gathering saved acoustic data

SCARI logs raw acoustic data by default to a microSD card on the endcap assembly, in `.wav` format, regardless of whether the downstream Linux SBC is also logging the data or processing it in real time. To access these logged files, the pressure vessel must be opened.

### Opening the pressure vessel

First remove the locking cord from the end of the unit closest to the hydrophone.
![image](https://github.com/user-attachments/assets/b13c8b70-1d5f-45fe-ab45-e88cb835e79f)

Slow pull on the endcap, **without** twisting, to remove the hydrophone subassembly. Do not use a stainless steel screwdriver to pry open the gap - use the included pry tool if necessary. The endcap assembly is connected to the rest of SCARI by a ribbon cable. It is possible to retrieve the SD card without disconnecting the ribbon cable.

![image](https://github.com/user-attachments/assets/be219787-42b4-45c6-8e3e-74e504807e97)

### Extracting the microSD card

To remove the microSD card, gently press the card in to eject the spring-loaded card.

![image](https://github.com/user-attachments/assets/0e5450a6-9a1f-4c01-bc60-982c7d4e86fe)

The card will sit slightly out of the socket when ready to remove.

![image](https://github.com/user-attachments/assets/8f648146-af67-4ccb-9ba8-7f4e243b3c7b)

For most purposes, this is all the access needed. Once the data is copied, the card can be erased, formatted and reinserted. See [SD Card notes](https://github.com/appliedoceansciences/scari/wiki/SD-Cards) for more information.

### Closing

To close the endcap, gently fold the cable over as shown in the below photo.

![image](https://github.com/user-attachments/assets/acef4f26-5359-4e79-8286-c15aab29a7f5)

If the ribbon cable was disconnected, take care to ensure it is reconnected in the correct orientation. 

Slowly press the endcap down. If any resistance is met, stop immediately and ensure the ribbon cable is not pinched.

Once reattached, insert the locking cord again. 

## O-rings

There are 6 o-rings on a SCARI:

- 4 Bore seals that seal the end caps to the main tube.
- 1 Face seal that seals the vent or subconn bulkhead
- 1 Face seal that seals the hydrophone to the top end cap
- The bore seals are Buna-N 70A 1/16 Fractional Width, Dash Number 030
- The face seals are Buna-N 70A 1/16 Fractional Width, Dash Number 013
- The subconn face seal is a Buna-N 70A 1/16 Fractional Width, Dash Number 014

Each o-ring should receive a light coating of Molykote 111 or other suitable o-ring grease, and each sealing surface should be inspected for debris (dust/hair) and scratches.

## Guard

The hydrophone element is located under a guard to protect the sensor element. The guard consists of four aluminum spacers, a 316 stainless steel circular plate, and a resin printed cover to minimize flow noise. The guard may be removed if desired by user (TODO: write guard maintenance).

## Flashing the DAQ microcontroller

The DAQ microcontroller can be placed into bootloader mode in one of several ways:

- Pressing the physical reset button on the endcap PCB twice within an 0.5 second period

- Issuing a `flash` command via the UART 

- Opening the USB CDC device, setting its logical baud rate to 1200, and closing it again, such as with `stty hupcl speed 1200 < /dev/ttyACM0`

On headless Linux, you may have to then manually mount the fake USB mass storage device exposed by the bootloader.

Once the bootloader is running, flash the compiled firmware by running the following command, assuming the [uf2conf.py](https://github.com/microsoft/uf2/) repository has been cloned at the given path: `~/Downloads/uf2/utils/uf2conv.py -b 0x4000 scari.bin`
