ZigBee stick v4 (RF-STAR modules)Boards for stick v4 based on RF-STAR modules (chips cc2652p / cc1352p)

The entire family of coordinators based on cc1352p / cc2652p chips was given the general name ZigBee stick v4 , because is the heirs of the stick v3 .

RF-STAR modules with cc2652p / cc1352p chips are somewhat more expensive than Ebyte modules , but at the same time they have options with an IPX connector and an external antenna output on the board. I recommend using modules like RF-BM-2652P2 with a soldered IPX connector - there is the least trouble with such modules. You can buy modules, for example, in this store .

The modules are compatible with Koenkk's Launchpad firmware . Use the firmware named CC1352P2_CC2652P_launchpad _ *. Zip.

I made a coordinator firmware based on patches from Koenkk . The features of the firmware can be found in the description.

Devices are flashed via jtag similarly to the cc2538 chip , but the CC1352P1F chip should be selected. After the first firmware via jtag, it is possible to flash without using the programmer via the backdoor bootloader. Checklist for the firmware in this archive .

Below are the devices (ZigBee coordinators) based on these modules.

Dimensions and type of components:

C1,2 - b-case.C3.4 - 0805R1-3 - 0805LED1 - green, LED2 - red. (0805) !!! Attention! Solder the green LED in place R, red - in place GButtons 3 * 4mm.PCB thickness - 1.6mm.Board for the factory case.

PCB for VG-S48 / AK-N-12 housing

 

Auto BSL elements are used to automatically activate the bootloader when flashing. They do not need to be installed, but then you will have to press the buttons (information in the memo ). Transistors - NPN, for example BC847C in SOT-23 package (marking 1G).

Both USB-A and Micro-USB can be used.

Attention! The LED markings on the board are mixed up! Solder the green LED in place R, red - in place G.

The device uses a CH340C USB-UART chip (exactly "C" at the end!). Because of this, the port in the zigbee2mqtt config will NOT be ttyAMA0!

It will be something like this:

serial: port: /dev/ttyUSB0 # <--- уточнить, какой порт в системе появился при включении стика advanced: baudrate: 115200 rtscts: false 

Gerberas of this board.

Shield for single board.

Shield for single board Raspberry Pi, Orange Pi and GPIO compatible. Installed on the edge of the GPIO comb (for Raspbery Pi 2..4, these are pins 1-10).

 

It should be remembered that the use of USB3 on a single board can negatively affect the performance of the shield (however, this is also true for USB sticks).

See the cheat sheet for basic information on configuring single board devices .

Gerberas of this board.


