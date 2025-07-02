## General Description

![image](https://github.com/user-attachments/assets/b9312730-0dc7-4168-8974-1bd498ac64ee)

The Smart Relays HAT is a stackable expansion card for Raspberry Pi. It is compatible with all
Raspberry Pi versions from Zero to 5. Stackable to 8 layers, the card can add up to 32 power relays and 32 universal inputs in an extremely compact, industrial‑grade form‑factor.

Pluggable connectors make the card easy to use when multiple cards are stacked up. Loads of up to 10A
and 240V can be switched by all relays. Status LEDs show when relays are on or off, when the
inputs are activated and are also programmable.

The card has also an RS485 driver which can communicate with other industrial equipment using the
MODBUS protocol.

Mechanically, the Smart Relays card adheres to the Sequent Microsystems Modular Industrial
format. It can be installed in the free 3D printable stackable enclosure. All the cards in this format have
the same mechanical specifications.


## Features

- Four relays with integrated HALL effect sensors on loads
- Four Analog inputs reading temperature from 10K thermistors, or
- Four Digital inputs reading dry contact or 24V opto-isolated signals
- Eight layer stackable to 32 relays and 32 inputs
- Pluggable connectors (26-16AWG wires) on all inputs and relay contacts
- Normal-Open and Normal-Close contacts on all relays
- Hardware watchdog power cycles the Pi on software lockup
- Command Line, Python Drivers, Node-Red Nodes, OpenPLC module, Arduino Library, HomeAssistant Integration

Up to eight cards can be stacked on top of one Raspberry Pi. The Smart Relays cards share a serial
I2C bus using only two of the Raspberry Pi’s GPIO pins to manage all eight cards. This feature leaves the
remaining 24 GPIOs available for the user.

## What Is In Your Kit

1. Smart Relays card for Raspberry Pi

![image](https://github.com/user-attachments/assets/bd8c8abe-eb83-4b90-af86-2d75ec95ed8e)

2. Mounting hardware
    - Four M2.5x18mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/4relind-rpi/assets/63238534/8ad990ee-66dc-4284-95f6-97cfc5560caa)

3. Four Jumpers

![image](https://github.com/user-attachments/assets/aa38005e-46aa-41e2-9ae7-a078491c67f0)

> The jumpers are used to select the input modes. See [Input Operating Modes](#input-operating-modes) section for more info

4. All the required female mating connectors.

![image](https://github.com/SequentMicrosystems/4relind-rpi/assets/63238534/2ff397e4-ec3f-4749-9dea-5fd505b7b804)


## Quick Start-Up Guide

1. Plug your Smart Relays card on top of your Raspberry Pi and power up the system.

2. Enable I2C communication on Raspberry Pi using raspi-config.

3. Install the Smart Relays CLI software from github.com:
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

![image](https://github.com/user-attachments/assets/889c9790-ad03-458e-9293-65a3bc0fbbed)

The Smart Relays card comes with appropriate mounting hardware. Up to eight cards can be
stacked on top of one Raspberry Pi.

A power LED indicates when the board is active. The LED flashes at 0.5s interval, indicating also that the
local processor is up and running.

Four LEDs indicate the status of their respective relay. A LED is lit when the corresponding relay is
energized. Other four LEDs indicate the status of the inputs. LEDs are lit when inputs are high. The
General Purpose Pushbutton is read by the local processor, which can be programmed to signal the
Raspberry Pi by setting low pin 37 of the Raspberry Pi GPIO connector (GPIO26). You can also read the
status of the pushbutton from the I2C interface.

The three left-most positions of the SW1 switch are used for selecting the stack level (explained in the next section). The three right-most switches are used to control the RS485 communication.


## Configuration DIP Switch

The 6 position DIP Switch selects the stack level and routes the RS485 to the Raspberry Pi serial port 1 (GPIO pins 14 and 15). The three leftmost positions are used for the stack level, as shown in the following section. Positions 4 and 5, when set to ON, disconnect the RS485 port from the local processor and connect it to Raspberry Pi. Position 6 is for the RS485 terminator. Set this switch on if your card is the last one on the RS485 chain.


## Stack Level

The 3 left positions of the switch are used to select the stack level of the card:

| | ![stack_level0](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/a5b46de1-3406-42ad-970a-71fb549f056a) | ![stack_level1](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/fa22ecaa-2fb6-4a6d-ad32-fd3c8b6d0253) | ![stack_level2](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/66fb28d9-cd26-4c0f-802d-9e26bc0a0f69) | ![stack_level3](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/489d24e5-fdc4-401b-922b-10f9081602ba) | ![stack_level4](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/4c4c1556-36ac-4e5a-be01-69bce14fbc5c) | ![stack_level5](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/6142e83b-ee67-4643-bc66-1c58df839609) | ![stack_level6](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/ba0d8fc6-2fbe-45e5-b2d0-01886863d0a1) | ![stack_level7](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/72aee1ff-1c3f-4166-bdf2-23af8569f498) |
|:---------------:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Stack Level** | 0  | 1  | 2  | 3  | 4  | 5  | 6  | 7  |
| **I2C Address** |0x0e|0x0f|0x10|0x11|0x12|0x13|0x14|0x15|


## RS-485 Communication

The Smart Relays contains a standard RS485 transceiver which can be accessed both by the local processor and by Raspberry Pi.
The desired configuration is set using the switches.

If switches are ON, Raspberry Pi can communicate with any device with an RS485 interface. In this
configuration the card is a passive bridge which implements only the hardware levels required by the
RS485 protocol. To use this configuration, you need to tell the local processor to release control of the
RS485 bus:


```bash
4rel4in 0 rs485wr 0 0 0 0 0
```

## Input Operating Modes

Each input channel can work in **one of two hardware modes**, selected with jumpers on 2 of the three pins next to the terminal block:

![image](https://github.com/user-attachments/assets/942e0348-040f-4629-9a49-e24d31efc532)

| Jumper position | Hardware mode | Typical use |
|:------------:|:----------------:|:-----------:|
| **Pins 1-2** | **Opto-coupled** | Pulse counting, quadrature encoders, PWM capture|
| **Pins 2-3** | **10k thermistor / dry-contact** | Temperature probes, dry contact closure |

> *(If the jumper is removed the channel is inactive.)*

- ### Opto-coupled mode (jumper on 1-2)


All inputs can be used to count transitions up to 4 kHz. For slow signals you can read the cumulative transition counts. For fast transitions you can read the PPS (pulse per second).

Inputs can be paired (1 with 2 and 3 with 4) to read quadrature encoder devices with up to 4000 PPS.

Inputs can also be used to read PWM signals, reading both the fill factor and the frequency. PWM
signals up to 100Hz can be processed with a resolution better than 1%. Faster signals up to 500Hz can also
be processed with 5% precision.

- ### 10k thermistor (jumper on 2-3 + 10k NTC between the terminals highlighted on the PCB)

- ### Dry contact (jumper on 2-3 + clean switch between the terminals highlighted on the PCB)


## Power Requirements

The Smart Relays card requires +5V power, supplied either from the Raspberry Pi expansion bus,
or from its own pluggable connector. The on-board relays are powered by the +5V (See Schematic).

**Raspberry Pi** current consumption:
- **250 mA** @ +5V (could be as high as 2A)

**Smart Relays Card** current consumption:
- **<50 mA** @ +5V (all relays **OFF**)
- **400 mA** @ +5V (all relays **ON**)

The connector, which powers the card, can supply up to 8A and is protected by a 3A resettable fuse. We
recommend using a 5V regulated power supply rated at 3A or higher. The Smart Relays card can
be stacked up to eight levels. A multi-stack configuration can be powered from any of the cards.


## Mechanical Specifications

![image](https://github.com/user-attachments/assets/2ab7c308-fe9b-41b6-bd3f-709eeb8ee560)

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

- Run `4rel4in -h` for online help.

- After installing the software, you can update it to the latest version with the commands:
```bash
cd ~/4rel4in-rpi
git pull
sudo make install
```

## Examples

> **General syntax:** `4rel4in <stack-level> <command> [other-arguments]`

> **Tip** - If you have only one Smart-Relays card plugged in, the *stack-level* is `0`.

- ### Turn relay number 2 ON

```bash
# General syntax:
# 4rel4in <stack-level> relwr <relay-number> <state>

4rel4in 0 relwr 2 1
```

- ### Read instantaneous current on relay 1

```bash
# Query the live (instantaneous) current flowing through relay 1
4rel4in 0 crtrd 1
```

- ### Read RMS current on relay 1

```bash
# Query the RMS (root-mean-square) current on relay 1
4rel4in 0 crtrmsrd 1
```

What is RMS?
For AC or rapidly varying signals, the current is constantly swinging above
and below zero. RMS is a kind of smart average: the device squares every
sample (so negatives become positive), averages those squares over a full
cycle, and then takes the square root.
The result is the effective or “DC-equivalent” current - the number that
tells you how much heat the load will generate and how thick your wires need
to be.

When to use it:
- Any AC load (motors, heaters, lamps on the mains, etc.)
- Noisy or pulsed DC where the current isn’t steady


You can read more about RMS on [wiki](https://en.wikipedia.org/wiki/Root_mean_square#In_common_waveforms)

---

- ### Two-point current calibration

Calibrating stores a line (offset + gain) so readings match a trusted meter.

1. **Apply your first known current** (e.g. *1.021 A*) through **relay 3**
2. **Store that point**:

   ```bash
   4rel4in 0 crtcal 3 1.021
   ```
3. **Apply a second, significantly different current** (the farther apart, the more accurate),
   e.g. *6.376 A*, and **store it**:

   ```bash
   4rel4in 0 crtcal 3 6.376
   ```

Your relay-3 current channel is now calibrated.
-  After calibration, verify with an intermediate current to confirm linearity.


- ### Reset calibration (if you made a mistake)

```bash
# Clear all calibration data for relay 3 and revert to factory defaults
4rel4in 0 crtcrst 3
```

---

### For Python usage examples and API details, use the [Python REAMDE](https://github.com/SequentMicrosystems/4rel4in-rpi/blob/main/python/README.md)