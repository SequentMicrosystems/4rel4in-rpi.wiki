## General Description

![image](https://github.com/SequentMicrosystems/4relind-rpi/assets/63238534/9add11ef-23fa-499d-bd9d-fa3a9ba10f8b)

The 4 Relays 4 Inputs card is a stackable expansion card for Raspberry Pi. It is compatible with all
Raspberry Pi versions from Zero to 5. It offers a compact and inexpensive solution for adding up to 32
relays to your Raspberry Pi project. In addition, the card can read 4 optically isolated, digital inputs,
ranging from 3V to 240V AC or DC.

Pluggable connectors make the card easy to use when multiple cards are stacked up. Loads of up to 8A
and 240V can be switched by all relays. Status LEDs show when relays are on or off and also when the
inputs are activated.

Each relay has a corresponding LED installed on the long side of the card which turns on when the relay
is energized. A LED also shows when power is applied to the board. A pushbutton permits the user to
issue a command to Raspberry Pi or to shut it down (a script is required for the desired application).
Each input has also a corresponding LED which shows when a signal is present.

The card has also an RS485 driver which can communicate with other industrial equipment using the
MODBUS protocol.

Mechanically, the 4 Relays 4 Inputs card adheres to the Sequent Microsystems Modular Industrial
format. It can be installed in the free 3D printable stackable enclosure. All the cards in this format have
the same mechanical specifications.


## Features

- Four relays with status LEDs
- Four universal optically isolated inputs with status LEDs
- Eight layer stackable to 32 relays and 32 inputs
- Pluggable connectors (26-16AWG wires) on all inputs and relay contacts
- Normal-Open and Normal-Close contacts on all relays
- 8A /240VAC, 8A/30VDC relay loads
- 3V-24V and 24V-240V, AC/DC inputs
- RS485 Port with TVS protection
- Software self-test
- Command Line, Node-RED and Python Drivers

Up to eight cards can be stacked on top of one Raspberry Pi. The 4-RELAYS-4-INPUTS cards share a serial
I2C bus using only two of the Raspberry Pi’s GPIO pins to manage all eight cards. This feature leaves the
remaining 24 GPIOs available for the user.

#### New Features For Version 4

The 4.0 release of the card replaced the I/O expander with a local processor. This enhancement allowed
us to add several new features:

- Independent RS485 (no Raspberry Pi needed)
- MODBUS protocol allows the card to be controlled from any PLC
- Transition counters to 400 Hz on all inputs
- Input counters with cumulative or PPS (pulse per second) reading up to 400 Hz
- 2 x Quadrature encoder inputs reading up to 400 PPS
- PWM inputs on each channel, reading both the fill factor and the frequency

## What Is In Your Kit

1. 4 Relays 4 Inputs card for Raspberry Pi

![image](https://github.com/SequentMicrosystems/4relind-rpi/assets/63238534/c6790c20-173f-4174-a729-9f3eeaee868a)

2. Mounting hardware
    - Four M2.5x18mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/4relind-rpi/assets/63238534/8ad990ee-66dc-4284-95f6-97cfc5560caa)

3. All the required female mating connectors.

![image](https://github.com/SequentMicrosystems/4relind-rpi/assets/63238534/2ff397e4-ec3f-4749-9dea-5fd505b7b804)


## Quick Start-UP Guide

1. Plug your 4 Relays 4 Inputs card on top of your Raspberry Pi and power up the system.

2. Enable I2C communication on Raspberry Pi using raspi-config.

3. Install the 4rel4in software from github.com:
```bash
cd
git clone https://github.com/SequentMicrosystems/4rel4in-rpi.git
cd 4rel4in-rpi
sudo make install
```

4. Run the software:
```bash
4rel4in
```
> The program will respond with a list of available commands.


## Board Layout

![image](https://github.com/SequentMicrosystems/4relind-rpi/assets/63238534/04d28956-8dc8-49df-a70d-5ac37a8f1386)

The 4 Relays 4 Inputs card comes with appropriate mounting hardware. Up to eight cards can be
stacked on top of one Raspberry Pi.

A power LED indicated when the board is active. The LED flashes at 0.5s interval, indicating also that the
local processor is up and running.

Four LEDs indicate the status of their respective relay. A LED is lit when the corresponding relay is
energized. Other four relays indicate the status of the inputs. LEDs are lit when inputs are high. The
General Purpose Pushbutton is read by the local processor, which can be programmed to signal the
Raspberry Pi by setting low pin 37 of the Raspberry Pi GPIO connector (GPIO26). You can also read the
status of the pushbutton from the I2C interface.

The three right-most positions of the SW1 switch block are used for selecting the stack level (see next
section). The three left-most positions are used to control the RS485 communication.


## Stack Level

The 3 right most positions of the switch are used to select the stack level of the card:

| | ![stack_level0](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/a5b46de1-3406-42ad-970a-71fb549f056a) | ![stack_level1](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/fa22ecaa-2fb6-4a6d-ad32-fd3c8b6d0253) | ![stack_level2](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/66fb28d9-cd26-4c0f-802d-9e26bc0a0f69) | ![stack_level3](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/489d24e5-fdc4-401b-922b-10f9081602ba) | ![stack_level4](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/4c4c1556-36ac-4e5a-be01-69bce14fbc5c) | ![stack_level5](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/6142e83b-ee67-4643-bc66-1c58df839609) | ![stack_level6](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/ba0d8fc6-2fbe-45e5-b2d0-01886863d0a1) | ![stack_level7](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/72aee1ff-1c3f-4166-bdf2-23af8569f498) |
|:---------------:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Stack Level** | 0  | 1  | 2  | 3  | 4  | 5  | 6  | 7  |
| **I2C Address** |0x0e|0x0f|0x10|0x11|0x12|0x13|0x14|0x15|


## RS-485 Communication

The 4 Relays 4 Inputs card contains a standard RS485 transceiver which can be driven from the serial
port of the Raspberry Pi or from the local processor.

The left most position (485-TERM) is used for the RS485 terminator. Turn the switch ON if the card is the
last on the RS485 chain. The next two positions (485-TX and 485-RX) select the master of the RS
port. Turn these two ON if you want to drive the RS485 port from the Raspberry Pi. Let them OFF if you want
to drive the port from the local processor.

## Extended Functions Of The Inputs

All inputs can be used to count transitions up to 400 Hz. For slow signals you can read the cumulative
transition counts. For fast transitions you can read the PPS (pulse per second).

Inputs can be paired (1 with 2 and 3 with 4) to read quadrature encoder devices with up to 400 PPS.

Inputs can also be used to read PWM signals, reading both the fill factor and the frequency. PWM
signals up to 100Hz can be processed with resolution better than 1%. Faster signals up to 500Hz can also
be processed with 5% precision.


## Power Requirements

The 4 Relays 4 Inputs card requires +5V power, supplied either from the Raspberry Pi expansion bus,
or from its own pluggable connector. **It can also be powered by 24V from its pluggable connector**. The on-board relays are powered by the +5V (See Schematic).

**Raspberry Pi** current consumption:
- **250 mA** @ +5V (could be as high as 2A)

**4-RELAYS-4-INPUTS Card** current consumption:
- **10 mA** @ +5V (all relays **OFF**)
- **400 mA** @ +5V (all relays **ON**)

The connector which powers the card can supply up to 4A and is protected by a 3A resettable fuse. We
recommend using a 5V regulated power supply rated at 3A or higher. The 4 Relays 4 Inputs card can
be stacked up to eight levels. A multi-stack configuration can be powered from any of the cards.


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/4relind-rpi/assets/63238534/37d83ed8-97fa-4cf2-9f06-c5adf4088cae)

The card is compatible with any card manufactured by Sequent Microsystems and can be mounted in
any order. You may also inter-mix cards from other vendors, assuming they do not use the same I2C
address. It can be installed in the 3D-printable modular enclosure available for download from our
website.


## Software Setup

1. Have your Raspberry Pi ready with the [latest OS](https://www.raspberrypi.com/software/).

2. Enable I2C communication:
```bash
sudo raspi-config
```

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/4b93204a-8db0-468b-a18e-b60b4f5c4a14)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/affc465d-70b1-48da-9c72-4738f5d4d634)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/e6b73bcf-a14a-4588-b693-0d00064c00dd)

3. Install the 4relind software from github.com:

```bash
cd
git clone https://github.com/SequentMicrosystems/4relind-rpi.git
cd 4rel4in-rpi
sudo make install
```

4. Run the software:
```bash
4rel4in
```
> The program will respond with a list of available commands.

- Run `4rel4in -h` for online help.

- After installing the software, you can update it to the latest version with the commands:
```bash
cd ~/4rel4in-rpi
git pull
sudo make install
```