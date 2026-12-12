[English](README.md) | [日本語](README.ja.md)

# UPDI Unbricker (Rev. 4)

## Overview

This board is a UPDI programmer for AVR DD, DU, EA, EB, and LA-series 7.5 V high-voltage (HV) programming and modern ATtiny-series (tinyAVR 0/1/2) 12 V HV programming.
It injects HV pulses to restore programming capability when the UPDI pin has been accidentally or deliberately reconfigured, preventing normal UPDI programming with a standard UPDI tool.

The UPDI section of the circuit is based on the design from [UPDI Adapter for AE-CH9102F (Rev. 3)](https://github.com/k-takata/PCB_UPDI_for_AE-CH9102F), and it includes an automatic mode switch controlled by the RTS signal.

## Supported scope

| Item | Status | Notes |
|------|--------|-------|
| AVR Dx/Ex 7.5 V HV UPDI | Supported | Applies 7.5 V pulse to RESET pin |
| ATtiny 12 V HV UPDI | Supported | Applies 12 V pulse to UPDI pin |
| Normal UPDI programming | Supported | SerialUPDI is used as the programmer |
| Devices verified so far | AVR64DD28, ATtiny1604, ATtiny402, etc. | As of README creation |

## Software used

* KiCad 10.0
* Arduino IDE 2.3.10
  - [megaTinyCore](https://github.com/SpenceKonde/megaTinyCore) 2.6.11

## Switch and jumper roles

This board switches operating modes using four switches and one jumper.

| Part | Role | Main setting |
|------|------|--------------|
| SW1 | Enables/disables HV pulse generation | OFF = safe mode, ON = HV programming enabled |
| SW2 | Selects target supply voltage | Choose 5 V or 3.3 V |
| SW3 | Enables/disables power output from this board to the target | ON = power supplied, OFF = avoids double-powering when externally powered |
| SW5 | Selects communication mode | UPDI, UART, or Auto |
| J2 | Selects programming target | FW = firmware write, Target = target programming |

Set J2 to the FW side for firmware programming and the Target side for UPDI programming.
In the FW state, your PC connects to U4 to program it. In the Target state, it connects to the target device for UPDI communication and HV programming.

## Quick start

Before first use, write the firmware to the onboard MCU (U4).

1. Set J2 to the **FW** side.
2. Open `src/updi_unbricker/updi_unbricker.ino` in Arduino IDE and select the appropriate board and chip.
3. Set the programmer to SerialUPDI and write the firmware to U4.
4. After programming, return J2 to the **Target** side.
5. Connect either J5 or J6 according to the target device, and configure SW2 and SW3 as needed. (Set SW3 to ON if the board should supply power to the target.)
6. Turn SW1 ON to enable the HV circuit, then press the START button to inject the HV pulse.
7. In Arduino IDE, set the programmer to SerialUPDI and perform normal programming.

See “Usage” for detailed procedures.

## Safety precautions

* The UPDI pin on J5 outputs a 12 V HV pulse. The RESET pin on J6 outputs a 7.5 V HV pulse. Always verify the target circuit's voltage tolerance and protection measures.
* If the target is powered from an external source, set SW3 to OFF to avoid double-powering.
* When running HV, it is recommended to leave J3 disconnected.
* For the first test, avoid the complete target board if possible; use a bare chip or a minimal setup instead.

## Schematic

[![schema](images/schema-rev4.png)](images/schema-rev4.pdf)

## PCB layout

![PCB pattern](images/pcb-pattern-rev4.png)

## BOM

| Reference | Quantity | Value | Description |
|-----------|----------|-------|-------------|
| C1, C4 | 2 | 10 μF | 1608M |
| C2 | 1 | 22 μF | 2012M, ≥ 10 V |
| C3, C6 | 2 | 0.1 μF | 1608M |
| C5 | 1 | 10 μF | 2012M, ≥ 25 V |
| C7 | 1 | 33 pF | 1608M |
| D1, D3-D5 | 4 | [BAT43WS](https://jlcpcb.com/partdetail/hongjiacheng-BAT43WS/C7502693) | (Or [SD103AWS](https://jlcpcb.com/partdetail/hongjiacheng-SD103AWS/C7420360)) Small signal Schottky diode, SOD-323 |
| D2 | 1 | [BZT52C5V6](https://jlcpcb.com/partdetail/hongjiacheng-BZT52C5V6/C19077402) | 5.6 V Zener diode, SOD-123, for overvoltage protection (\*1) |
| D6 | 1 | [1N5819WS](https://jlcpcb.com/partdetail/GuangdongHottech-1N5819WS/C191023) | Schottky diode, SOD-323, ≥ 300 mA |
| D7 | 1 | [BZT52C3V6](https://jlcpcb.com/partdetail/hongjiacheng-BZT52C3V6/C19077397) | (Or [MM1Z3V6](https://jlcpcb.com/partdetail/hongjiacheng-MM1Z3V6/C22379457)) 3.6 V Zener diode, SOD-123; adjust value as needed for LED D8 (3.0 V to 3.6 V) (\*2) |
| D8 | 1 | [NCD0805R1](https://jlcpcb.com/partdetail/85425-NCD0805R1/C84256) | Red LED, 2012M, VDD voltage indicator |
| D9 | 1 | [KT-0805G](https://jlcpcb.com/partdetail/Hubei_KENTOElec-KT0805G/C2297) | Green LED, 2012M, VDD voltage indicator |
| D10 | 1 | [BZT52C7V5](https://jlcpcb.com/partdetail/hongjiacheng-BZT52C7V5/C19077405) | 7.5 V Zener diode, SOD-123 (\*3) |
| D11 | 1 | Optional | 5.6 V Zener diode, DO-41 (\*1) |
| D12 | 1 | Optional | 3.6 V Zener diode, DO-35 (\*2) |
| D13 | 1 | Optional | 7.5 V Zener diode, DO-41 (\*3) |
| D14 | 1 | [KT-0805Y](https://jlcpcb.com/partdetail/Hubei_KENTOElec-KT0805Y/C2296) | Yellow LED, 2012M, HV indicator |
| F1 | 1 | [SMD1206P050TF](https://jlcpcb.com/partdetail/21511-SMD1206P050TF/C20799) | (Or [MF-NSMF050-2](https://akizukidenshi.com/catalog/g/g115300/)) Resettable fuse, 0.5 A, 3216M |
| J1 | 1 | [TYPE-C16PIN](https://jlcpcb.com/partdetail/SHOUHAN-TYPEC16PIN/C393939) | (Or [5077CR-16-SMC2-BK-TR](https://akizukidenshi.com/catalog/g/g114356/)) USB Type-C receptacle |
| J2 | 1 |  | 1 × 3 pin header for selecting the programming target |
| J3 | 1 |  | [L-shaped 1 × 6 pin socket](https://akizukidenshi.com/catalog/g/g109862/) for TTL serial connection |
| J5 | 1 |  | 1 × 3 pin socket for ATtiny UPDI connection |
| J4 | 1 |  | 1 × 3 pin header for RTS/DTR switching |
| J6 | 1 |  | 1 × 4 pin socket for AVR Dx/Ex UPDI connection |
| J7 | 1 |  | 1 × 4 pin header for firmware programming (\*4) |
| L1 | 1 | [DFE322512F-100M=P2](https://jlcpcb.com/partdetail/1423957-DFE322512F_100MP2/C1333678) | 10 μH, ≥ 300 mA |
| (Q1, Q2) | - | - | Not used |
| Q3, Q6, Q8 | 3 | [BSS138](https://jlcpcb.com/partdetail/hongjiacheng-BSS138/C7420339) | N-ch MOSFET |
| Q5, Q7 | 2 | [BSS84](https://jlcpcb.com/partdetail/hongjiacheng-BSS84/C7420340) | P-ch MOSFET |
| Q4 | 1 | [AO3401A](https://jlcpcb.com/partdetail/Alpha_OmegaSemicon-AO3401A/C15127) | (Or [SSM3J332R](https://akizukidenshi.com/catalog/g/g115985/)) P-ch power MOSFET |
| R1, R15 | 2 | 470 Ω | 1608M |
| R2, R3 | 2 | 5.1 kΩ | 1608M |
| R4 | 1 | 100 kΩ | 1608M |
| R5 | 1 | 220 Ω | 1608M |
| R6-R8, R16-R20 | 8 | 10 kΩ | 1608M |
| R9 | 1 | 2.7 kΩ | 1608M; adjust according to LED D14 |
| R10 | 1 | 470 kΩ 1% | 1608M (\*5) |
| R11 | 1 | 10 MΩ 1% | 1608M (\*5) |
| R12 | 1 | 51 kΩ 1% | 1608M (\*5) |
| R13 | 1 | 220 Ω | 1608M; adjust according to LED D8 (47 Ω to 220 Ω) |
| R14 | 1 | 15 kΩ | 1608M; adjust according to LED D9 |
| SW1-SW3 | 3 | [SS-12D00G3](https://akizukidenshi.com/catalog/g/g115707/) | Slide switch, SPDT, PCB mount |
| SW4 | 1 |  | Push button switch, 6 mm, START button |
| SW5 | 1 | [MSS23D18](https://aliexpress.com/item/4000697177928.html) | Slide switch, DP3T |
| U1 | 1 | [CH340K](https://jlcpcb.com/partdetail/WCH_Jiangsu_Qin_Heng-CH340K/C968586) | ([AliExpress](https://aliexpress.com/item/1005006003024628.html)) USB to serial converter |
| U2 | 1 | [AMS1117-3.3](https://jlcpcb.com/partdetail/Advanced_MonolithicSystems-AMS1117_33/C6186) | (Or [LM1117GS-3.3](https://akizukidenshi.com/catalog/g/g116989/)) 3.3 V regulator |
| U3 | 1 | [74LVC1G3157](https://jlcpcb.com/partdetail/JSMSEMI-SN74LVC1G3157DBVRJSM/C44512789) | ([AliExpress](https://aliexpress.com/item/4000580902520.html)) Analog switch (SPDT), SOT-23-6 |
| U4 | 1 | [ATtiny402-SSNR](https://jlcpcb.com/partdetail/MicrochipTech-ATTINY402SSNR/C616056) | Or [ATtiny412-SSNR](https://jlcpcb.com/partdetail/MicrochipTech-ATTINY412SSNR/C1337190) ([AliExpress](https://aliexpress.com/item/1005004626533107.html)) |
| U5 | 1 | [TPS61040DBVR](https://jlcpcb.com/partdetail/TexasInstruments-TPS61040DBVR/C7722) | Step-up converter |

(\*1) Install either D2 or D11.  
(\*2) Install either D7 or D12.  
(\*3) Install either D10 or D13.  
(\*4) It is acceptable not to mount the pin header and instead use pogo pins or similar.  
(\*5) R10 and R11 are connected in parallel. Adjust the ratio of the effective resistance of R10∥R11 to the value of R12 to approximately 8.732.  

## About UPDI HV programming

UPDI (Unified Program and Debug Interface) is a programming method used in newer AVR devices.

UPDI uses a dedicated pin, but you can reconfigure the UPDI pin as a GPIO through fuse settings. However, if UPDI is disabled, the next UPDI programming attempt requires a special method to re-enable it. That method is high-voltage (HV) programming.

There are two types of HV programming. One is the 12 V pulse applied to the UPDI pin used in ATtiny devices, and the other is the 7.5 V pulse applied to the RESET pin used in AVR Dx/Ex devices.

1. ATtiny series:  
   Apply a 12 V pulse to the UPDI pin within 8.8 ms after power-on reset (POR), with a width of 100 μs to 1 ms.  
   If the pulse is not applied within the required time after POR, the pin function may interfere with the intended operation.
2. AVR Dx/Ex series:  
   Apply a 7.5 V pulse to the RESET pin for at least 10 μs, then send a valid UPDI key within 65 ms.  
   If the UPDI key transmission is not completed in time, a reset is triggered automatically.  
   (The UPDI key includes three types: the Chip Erase key, the NVMPROG key, and the USERROW-Write key.)  
   Unlike ATtiny devices, AVR Dx/Ex series have a separate RESET pin, and it cannot be used as an output pin; there are no POR-to-HV-pulse timing restrictions.  
   (In this document, "AVR Dx/Ex" also includes the AVR LA series, which uses the same HV programming method (a 7.5 V pulse on the RESET pin).)

For safety, this board uses separate connectors for ATtiny and AVR Dx/Ex devices.
For simplified processing, this board resets both ATtiny and AVR Dx/Ex devices with POR, then applies an HV pulse, and finally sends the NVMPROG key. POR is unnecessary for AVR Dx/Ex, and sending the NVMPROG key is unnecessary for ATtiny, but it should be harmless.

For AVR Dx/Ex series, locked devices may not accept the NVMPROG key in some cases. This board sends the Chip Erase key if you keep pressing the START button for over 5 seconds, and forcibly unlocks the device by erasing it.

**Specification of UPDI / RESET pins**

| Series | UPDI Pin as GPIO | Pins (UPDI / RESET) | Control Fuse | RESET Separation & Recovery (HV Pulse) |
| :--- | :---: | :--- | :--- | :--- |
| **AVR DA / DB** | **No** | Dedicated UPDI / PF6 (RESET) | `SYSCFG0` (No `UPDIPINCFG`) | Always operates as UPDI (PF6 configurable as RESET/GPIO) |
| **AVR DD / DU** | **Yes** | PF7 (UPDI) / PF6 (RESET) | `SYSCFG0.UPDIPINCFG = 0` | Recovery requires **HV pulse (≤ 8.5 V) on PF6 (RESET)** |
| **AVR EA / EB** | **Yes** | PF7 (UPDI) / PF6 (RESET) | `SYSCFG0.UPDIPINCFG = 0` | Recovery requires **HV pulse (≤ 8.5 V) on PF6 (RESET)** |
| **AVR LA** | **Yes** | PF7 (UPDI) / PF6 (RESET) | `PINCFG.UPDIPINCFG = 0` | Recovery requires **HV pulse (≤ 8.5 V) on PF6 (RESET)** |
| **megaAVR 0** | **No** | Dedicated UPDI / PF6 (RESET) | `SYSCFG0` (No `UPDIPINCFG`) | Always operates as UPDI (PF6 configurable as RESET/GPIO) |
| **tinyAVR 0 / 1**<br>(All packages) | **Yes** | **PA0** (Shared UPDI / RESET / GPIO) | `SYSCFG0.RSTPINCFG[1:0]`<br>- `0x0`: GPIO / `0x1`: UPDI / `0x2`: RESET | **No RESET separation**. Recovery requires **12 V HV pulse on PA0** when set to GPIO/RESET |
| **tinyAVR 2**<br>(14-pin) | **Yes** | **PA0** (Shared UPDI / RESET / GPIO) | `SYSCFG0.RSTPINCFG[1:0]`<br>- `0x0`: GPIO / `0x1`: UPDI / `0x2`: RESET | **No RESET separation**. Recovery requires **9 – 12 V HV pulse on PA0** when set to GPIO/RESET |
| **tinyAVR 2**<br>(20 / 24-pin) | **Yes** | **PA0** (Shared UPDI / RESET / GPIO)<br>**PB4** (Alternate RESET pin) | `SYSCFG0.RSTPINCFG[1:0]`<br>- `0x3`: **UPDI (PA0) + RESET (PB4)** | **PB4 can be separated as external RESET**. Recovery requires **9 – 12 V HV pulse on PA0** if PA0 is changed |

**Reference material:**

* [ATtiny202/204/402/404/406 Data Sheet](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/ATtiny202-204-402-404-406-DataSheet-DS40002318A.pdf) [PDF]  
  See “30. UPDI - Unified Program and Debug Interface” and “33. Electrical Characteristics” (33.18. UPDI Timing).
* [AVR64DD32/28 Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/AVR64DD32-28-Complete-DataSheet-DS40002315.pdf) [PDF]  
  See “36. UPDI - Unified Program and Debug Interface” and “38. Electrical Characteristics” (38.5.18. UPDI).

## Devices verified

* AVR DD series
  - AVR64DD28
  - AVR64DD32
* AVR DU series
  - AVR64DU32
* AVR EA series
  - AVR64EA28
* AVR EB series
  - AVR16EB14
* AVR LA series
  - AVR16LA14
  - AVR32LA32
* tinyAVR 0 series
  - ATtiny1604
  - ATtiny402
* tinyAVR 1 series
  - ATtiny412
* tinyAVR 2 series
  - ATtiny3224
  - ATtiny3226

## Usage

### Connections

Connect J1 to the PC.

Connect the target using J5 or J6.
J5 is the connector for ATtiny devices.

| Pin | Function |
|-----|----------|
| 1 | VDD (5 V / 3.3 V) |
| 2 | GND |
| 3 | UPDI (max 12 V) |

The UPDI pin outputs a 12 V HV pulse, so the target circuit must be designed to tolerate this voltage.

On the Rev. 3 board, to communicate with an ATtiny via J5, a 10 kΩ pull-up resistor must be added between UPDI_TGT and VDD_TGT. See "Pull-up resistor for ATtiny (J5)".

J6 is the connector for AVR Dx/Ex devices and matches the UPDI v2 connector used by the [AVR Programming Adapter](https://www.microchip.com/en-us/development-tool/AC31S18A).

| Pin | Function | Color |
|-----|----------|-------|
| 1 | RESET (max 7.5 V) | White |
| 2 | VDD (5 V / 3.3 V) | Red |
| 3 | GND | Black |
| 4 | UPDI | Green |

The RESET pin outputs a 7.5 V HV pulse, so the target circuit must be designed to tolerate this voltage.

J3 is a standard 6-pin TTL serial connector. You can select pin 6 on J3 as either RTS or DTR by inserting a jumper on J4.

| Pin | Function | Color |
|-----|----------|-------|
| 1 | GND | Black |
| 2 | CTS | Brown |
| 3 | VDD (5 V / 3.3 V) | Red |
| 4 | TxD | Orange |
| 5 | RxD | Yellow |
| 6 | RTS / DTR | Green |

SW1 selects whether HV programming is enabled. For safety, it is normally recommended to keep it OFF. The yellow LED (D14) lights when SW1 is ON (HV is enabled).

SW2 selects the target supply voltage and the signal levels of J3, J5, and J6 from 5 V or 3.3 V. Even if the target is powered from an external source, set SW2 to match the target's voltage.

SW3 selects whether the board supplies power to the target. If set to ON, it supplies power; if set to OFF, it does not. If the target is already powered by another path, set this to OFF.

To power the target with this board, select the supply voltage with SW2 and set SW3 to ON. The illumination of LEDs changes with the supply voltage: green at 3.3 V and green + red at 5 V. If SW3 is OFF and the target is not connected, the LED is turned off. If the target is connected and powered externally, the LED lights from the target supply.

SW5 selects between the UPDI programming mode and the serial communication mode. If you set it to Auto, the mode is automatically selected. If you set it to UPDI, the UPDI programming mode is selected. If you set it to UART, the serial communication mode is selected.

### Firmware programming

#### Normal programming

To program the firmware to U4, configure and connect the switches and connectors as follows.

| Part | Setting / connection |
|------|---------------------|
| SW1 | Any |
| SW2 | 5 V |
| SW3 | Any |
| SW5 | Auto or UPDI |
| J1 | Connect PC |
| J2 | **FW** |
| J3 | Disconnected |
| J4 | Any |
| J5 | Disconnected |
| J6 | Disconnected |
| J7 | Disconnected |

Open the sketch in the `src` directory in Arduino IDE.  
Select the appropriate board and chip for the AVR mounted on U4.

| Part | Board | Chip |
|------|-------|------|
| U4 | megaTinyCore → ATtiny412/402/212/202 | ATtiny402 (or ATtiny412) |

ATtiny402 has been mainly used for verification, but ATtiny412 should also work. ATtiny2xx doesn't have enough flash memory.

Set the programmer to SerialUPDI to write the firmware.

#### HV programming for firmware recovery

If the UPDI pin of U4 has been disabled and you need to re-enable it via HV programming, you can recover the board by connecting another HV programmer to J7.

| Part | Setting / connection |
|------|---------------------|
| SW1 | Any |
| SW2 | Any |
| SW3 | Any |
| SW5 | Any |
| J1 | Disconnected |
| J2 | **Remove jumper** |
| J3 | Disconnected |
| J4 | Any |
| J5 | Disconnected |
| J6 | Disconnected |
| J7 | Connect another HV programmer |

To avoid effects from the 12 V pulse, remove the J2 jumper or set it to the Target side.  
Also disconnect all other connectors except J7.

### UPDI programming

#### Normal mode

Configure and connect the switches and connectors as follows.

| Part | Setting / connection |
|------|----------------------|
| SW1 | OFF for safety |
| SW2 | Select 5 V or 3.3 V according to the target |
| SW3 | Normally ON |
| SW5 | Auto or UPDI |
| J1 | Connect PC |
| J2 | **Target** |
| J3 | Connected or disconnected |
| J4 | Any |
| J5 / J6 | Connect the appropriate target connector |
| J7 | Disconnected |

SW3 is normally set to ON, but if the target is powered from another source, set it to OFF.  
J3 can remain connected without issue. When SW5 is set to Auto, the UPDI mode and serial communication mode are automatically switched by the RTS signal.

In the Arduino IDE, set the programmer to SerialUPDI, and programming can proceed normally.

#### HV programming

Configure and connect the switches and connectors as follows.

| Part | Setting / connection |
|------|----------------------|
| SW1 | **ON** |
| SW2 | Select 5 V or 3.3 V according to the target |
| SW3 | Normally ON |
| SW5 | Auto or UPDI |
| J1 | Connect PC |
| J2 | **Target** |
| J3 | Disconnected |
| J4 | Any |
| J5 / J6 | Connect the appropriate target connector |
| J7 | Disconnected |

SW3 is normally set to ON. For ATtiny targets in particular, keep it ON so this board supplies power.  
Connect either J5 or J6, depending on the target. Use J5 for ATtiny and J6 for AVR Dx/Ex. Connecting J5/J6 to the target circuit is fine as long as it supports HV, but connecting a bare chip is safer.  
J3 should remain disconnected.

With the connection set, press the START button. The board resets the target, sends the HV pulse and NVMPROG key, enabling UPDI. Then follow the usual Arduino IDE programming procedure; the device should be ready for programming.

For a locked AVR Dx/Ex device, keep pressing the START button for over 5 seconds; you can forcibly unlock the target by erasing it.

#### Error notification

If the board fails to enable UPDI or to erase the chip, it notifies the error by blinking the VDD indicator LEDs (D8/D9) after the operation. The number of blinks shows the cause.

| Blinks | Cause |
|--------|-------|
| 1 | UPDI could not be enabled. The UPDI line did not return to high after the enable pulse. Check the target connection (J5/J6), SW1, and SW3. |
| 2 | No response when reading the key status (Chip Erase). |
| 3 | The target did not accept the Chip Erase key. |
| 4 | No response when reading the lock status after Chip Erase. |
| 5 | Chip Erase did not finish in time. |

Notes:

* Blinking is done by switching the target power off and on, so the target is reset. The LEDs do not blink if SW3 is OFF or if the target is powered externally.
* A normal START press (without erasing) can only report 1 blink. The board cannot check whether the NVMPROG key was accepted.

### Serial communication

Configure and connect the switches and connectors as follows.

| Part | Setting / connection |
|------|----------------------|
| SW1 | OFF for safety |
| SW2 | Select 5 V or 3.3 V according to the target |
| SW3 | Normally ON |
| SW5 | Auto or UART |
| J1 | Connect PC |
| J2 | **Target** |
| J3 | Connect the target |
| J4 | Select according to purpose |
| J5 / J6 | Connected or disconnected |
| J7 | Disconnected |

J5/J6 may be connected without issue. When SW5 is set to Auto, the UPDI mode and serial communication mode are automatically switched by the RTS signal.  
You can select pin 6 on J3 as RTS or DTR by inserting a jumper on J4.

## AVRDUDE usage examples

Here is an example of setting fuses using [AVRDUDE](https://github.com/avrdudes/avrdude/). AVRDUDE requires v7.0 or later with SerialUPDI support. (v8.1 is used here.)

The command used in this example is:

```console
> avrdude -c <programmer> -p <device name> -P <port name> -b <baud rate> -v -U <memory operation>
```

(The `> ` at the beginning of the line is a prompt. You don't need to input it.)

The programmer is specified as `serialupdi`.  
The device name (part name) is described later.  
The port name is something like `COM8` on Windows.  
A baud rate such as `115200` or `230400` is recommended; it seems that higher rates do not work reliably.  
`-v` is an option for verbose output.  
The memory operation is described later.

### AVR64DD28

For AVR64DD28, the UPDI pin setting is controlled by the UPDIPINCFG bit in the SYSCFG0 fuse.

Use `-p 64dd28` to specify the device name.

#### Reading the fuse

To read SYSCFG0, specify `-U fuse5:r:-:h` (or `-U syscfg0:r:-:h`).
`fuse5` indicates SYSCFG0, `r` means read, `-` means standard output, and `h` means hexadecimal output.

```console
> avrdude -c serialupdi -p 64dd28 -P COM8 -b 115200 -v -U fuse5:r:-:h
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)
Reading fuse5/syscfg0 memory ...
Writing 1 byte to output file <stdout>
0xd9
Leaving NVM programming mode

Avrdude done.  Thank you.
```

The default value of SYSCFG0 is 0xd0, but it is currently set to 0xd9.

#### Change the UPDI pin to GPIO

Change the UPDIPINCFG bit (Bit 4) from 1 to 0 to switch the UPDI pin to GPIO.
Use `-U fuse5:w:0xc9:m` to set SYSCFG0 to 0xc9. `w` means write, and `m` means immediate value.

```console
> avrdude -c serialupdi -p 64dd28 -P COM8 -b 115200 -v -U fuse5:w:0xc9:m
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)
Reading 1 byte for fuse5/syscfg0 from input file 0xc9
in 1 section [0, 0]
Writing 1 byte (0xC9) to fuse5/syscfg0, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### Reading the fuse again

Read SYSCFG0 again. Since the UPDI pin has been changed to GPIO, the UPDI link cannot be established and the read fails.

```console
> avrdude -c serialupdi -p 64dd28 -P COM8 -b 115200 -v -U fuse5:r:-:h
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Error: UPDI link initialization failed
Error: initialization failed  (rc = -1)
 - double check the connections and try again
 - use -b to set lower baud rate, e.g. -b 57600
 - use -F to override this check
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### Press START to restore the UPDI pin

Pressing the START button temporarily makes UPDI usable again.
With that state, change the UPDIPINCFG bit back to 1 and restore the UPDI pin.

Use `-U fuse5:w:0xd9:m` to set SYSCFG0 back to 0xd9.

```console
> avrdude -c serialupdi -p 64dd28 -P COM8 -b 115200 -v -U fuse5:w:0xd9:m
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Device in NVM programming state, leaving programming mode
Device in reset status, trying to release it
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)
Reading 1 byte for fuse5/syscfg0 from input file 0xd9
in 1 section [0, 0]
Writing 1 byte (0xD9) to fuse5/syscfg0, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### Lock / unlock

You can lock a device by manipulating the Lock Key register. A locked device can no longer read data through UPDI. To unlock it, you must erase the device.

First, try reading the Lock Key register. Specify `-U lock:r:-:h`.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)
Reading lock memory ...
Writing 4 bytes to output file <stdout>
0x5c,0xc5,0xc5,0x5c
Leaving NVM programming mode

Avrdude done.  Thank you.
```

The Lock Key register is 4 bytes long, and its value is `0x5c,0xc5,0xc5,0x5c`.

If you write a different value to the register, the device becomes locked. Here, try writing `0x00`.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:w:0x00:m -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)
Reading 1 byte for lock from input file 0x00
in 1 section [0, 0]
Writing 1 byte (0x00) to lock, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

Read the Lock Key register again.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Device is locked
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Error: timeout waiting for device to unlock
Error: unable to enter NVM programming mode: device is locked

AVR device initialized and ready to accept instructions
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: double check chip or use -F to override this check
Leaving NVM programming mode

Avrdude done.  Thank you.
```

Because the device is locked, the UPDI communication cannot read the device signature, and the command fails.

As the error message says, retry with the `-F` option.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h -v -F
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Device is locked
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Error: timeout waiting for device to unlock
Error: unable to enter NVM programming mode: device is locked

AVR device initialized and ready to accept instructions
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Device signature = 00 00 00 (retrying)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Device signature = 00 00 00
Error: invalid device signature
Warning: expected signature for AVR64DD28 is 1E 96 1B
Reading lock memory ...
Error: unable to read byte at address 0x0000
Error: unable to read all of lock (rc = -2)
Leaving NVM programming mode

Avrdude done.  Thank you.
```

As the device is locked, you still cannot read the Lock Key register. To make the device readable again through UPDI, you need to erase the device. To erase the device, specify `-e`.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -e -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Device is locked
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Error: timeout waiting for device to unlock
Error: unable to enter NVM programming mode: device is locked

AVR device initialized and ready to accept instructions
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Unlocking the chip and trying again
Device signature = 1E 96 1B (AVR64DD28)
Leaving NVM programming mode

Avrdude done.  Thank you.
```

The error messages are confusing, but it shows "Unlocking the chip and trying again" afterward, meaning the device erase was performed and the device became readable again via UPDI.

If you read the Lock Key register again, you will see it has returned to its original value.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h
Reading lock memory ...
Writing 4 bytes to output file <stdout>
0x5c,0xc5,0xc5,0x5c

Avrdude done.  Thank you.
```

#### Lock and GPIO reconfiguration of the UPDI pin

Try locking the device and switching the UPDI pin to GPIO at the same time.
Specify `-U lock:w:0x00:m` and `-U fuse5:w:0xc9:m` together.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:w:0x00:m -U fuse5:w:0xc9:m -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)

Processing -U lock:w:0x00:m
Reading 1 byte for lock from input file 0x00
in 1 section [0, 0]
Writing 1 byte (0x00) to lock, 1 byte written, 1 verified

Processing -U fuse5:w:0xc9:m
Reading 1 byte for fuse5/syscfg0 from input file 0xc9
in 1 section [0, 0]
Writing 1 byte (0xC9) to fuse5/syscfg0, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

Read the Lock Key register as-is.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Error: UPDI link initialization failed
Error: initialization failed  (rc = -1)
 - double check the connections and try again
 - use -b to set lower baud rate, e.g. -b 57600
 - use -F to override this check
Leaving NVM programming mode

Avrdude done.  Thank you.
```

The UPDI link could not be established.

Press the START button and try again.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Device is locked
Device in reset status, trying to release it
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Error: timeout waiting for device to unlock
Error: unable to enter NVM programming mode: device is locked

AVR device initialized and ready to accept instructions
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: double check chip or use -F to override this check
Leaving NVM programming mode

Avrdude done.  Thank you.
```

The UPDI link is established, but because the device is locked, the device signature cannot be read, and the command fails.
You can recover it by specifying the `-e` option in the avrdude command, but alternatively, if you hold down the START button for more than 5 seconds, you can erase the device using this board alone without using the avrdude command.

After holding down the START button for more than 5 seconds, reading the Lock Key register shows that it has returned to its original value.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h
Reading lock memory ...
Writing 4 bytes to output file <stdout>
0x5c,0xc5,0xc5,0x5c

Avrdude done.  Thank you.
```

Erasing the device does not clear the fuse settings, so the UPDI pin configuration remains unchanged.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U fuse5:r:-:h
Reading fuse5/syscfg0 memory ...
Writing 1 byte to output file <stdout>
0xc9

Avrdude done.  Thank you.
```

To restore the UPDI pin setting, you need to write the original value back.

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U fuse5:w:0xd9:m
Reading 1 byte for fuse5/syscfg0 from input file 0xd9
Writing 1 byte (0xD9) to fuse5/syscfg0, 1 byte written, 1 verified

Avrdude done.  Thank you.
```


### ATtiny1604

For ATtiny1604, the UPDI pin setting is controlled by the RSTPINCFG bits in the SYSCFG0 fuse.

Use `-p t1604` to specify the device name.

#### Reading the fuse

To read SYSCFG0, specify `-U fuse5:r:-:h`.
`fuse5` indicates SYSCFG0, `r` means read, `-` means standard output, and `h` means hexadecimal output.

```console
> avrdude -c serialupdi -p t1604 -P COM8 -b 115200 -v -U fuse5:r:-:h
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : ATtiny1604
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 0: 16-bit, page oriented write
Entering NVM programming mode
Chip silicon revision: 0.0

AVR device initialized and ready to accept instructions
Device signature = 1E 94 25 (ATtiny1604)
Reading fuse5/syscfg0 memory ...
Writing 1 byte to output file <stdout>
0xf6
Leaving NVM programming mode

Avrdude done.  Thank you.
```

The default value of SYSCFG0 is 0xf6.

#### Change the UPDI pin to GPIO

Change the RSTPINCFG bits (Bit 3:2) from 1 to 0 to switch the UPDI pin to GPIO.
Use `-U fuse5:w:0xf2:m` to set SYSCFG0 to 0xf2. `w` means write, and `m` means immediate value.

Note that if you change the RSTPINCFG bits to 2 (SYSCFG0: 0xfa), the UPDI pin becomes the RESET pin.

```console
> avrdude -c serialupdi -p t1604 -P COM8 -b 115200 -v -U fuse5:w:0xf2:m
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : ATtiny1604
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 0: 16-bit, page oriented write
Entering NVM programming mode
Chip silicon revision: 0.0

AVR device initialized and ready to accept instructions
Device signature = 1E 94 25 (ATtiny1604)
Reading 1 byte for fuse5/syscfg0 from input file 0xf2
in 1 section [0, 0]
Writing 1 byte (0xF2) to fuse5/syscfg0, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### Reading the fuse again

Read SYSCFG0 again. Since the UPDI pin has been changed to GPIO, the UPDI link cannot be established, and the read fails.

```console
> avrdude -c serialupdi -p t1604 -P COM8 -b 115200 -v -U fuse5:r:-:h
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : ATtiny1604
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Error: UPDI link initialization failed
Error: initialization failed  (rc = -1)
 - double check the connections and try again
 - use -b to set lower baud rate, e.g. -b 57600
 - use -F to override this check
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### Press START to restore the UPDI pin

Pressing the START button temporarily makes UPDI usable again.
With that state, change the RSTPINCFG bits back to 1 and restore the UPDI pin.

Use `-U fuse5:w:0xf6:m` to set SYSCFG0 back to 0xf6.

```console
> avrdude -c serialupdi -p t1604 -P COM8 -b 115200 -v -U fuse5:w:0xf6:m
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : ATtiny1604
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 0: 16-bit, page oriented write
Entering NVM programming mode
Chip silicon revision: 0.0

AVR device initialized and ready to accept instructions
Device signature = 1E 94 25 (ATtiny1604)
Reading 1 byte for fuse5/syscfg0 from input file 0xf6
in 1 section [0, 0]
Writing 1 byte (0xF6) to fuse5/syscfg0, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### Lock / unlock

This is almost the same as AVR64DD28, so it is omitted here. Be careful about the difference in the `-p` option.

Also, the register for lock control is called Key Bits, and it is 1 byte.

#### Lock and GPIO reconfiguration of the UPDI pin

This is almost the same as AVR64DD28, so it is omitted here. Be careful about the difference in the `-p` option and the SYSCFG0 fuse value.


### AVR16LA14

AVRDUDE v8.2 or later is required for AVR LA series. v8.3 is used here.

For AVR16LA14, the UPDI pin setting is controlled by the UPDIPINCFG bit in the PINCFG fuse.

Use `-p 16la14` to specify the device name.

#### Reading the fuse

To read PINCFG, specify `-U fuse3:r:-:h` (or `-U pincfg:r:-:h`).
`fuse3` indicates PINCFG, `r` means read, `-` means standard output, and `h` means hexadecimal output.

```console
> avrdude -c serialupdi -p 16la14 -P COM8 -b 115200 -v -U fuse3:r:-:h
Avrdude version 8.3
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

User configuration file is not provided/readable

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR16LA14
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 5: 24-bit, page oriented
Entering NVM programming mode
Chip silicon revision: 1.1

AVR device initialized and ready to accept instructions
Device signature = 1E 94 54 (AVR16LA14)
Reading fuse3/pincfg memory ...
Writing 1 byte to output file <stdout>
0x2
Leaving NVM programming mode

Avrdude done.  Thank you.
```

The default value of PINCFG is 0x02.

#### Change the UPDI pin to GPIO

Change the UPDIPINCFG bit (Bit 1) from 1 to 0 to switch the UPDI pin to GPIO.
Use `-U fuse3:w:0x00:m` to set PINCFG to 0x00. `w` means write, and `m` means immediate value.

```console
> avrdude -c serialupdi -p 16la14 -P COM8 -b 115200 -v -U fuse3:w:0x00:m
Avrdude version 8.3
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

User configuration file is not provided/readable

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR16LA14
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 5: 24-bit, page oriented
Entering NVM programming mode
Chip silicon revision: 1.1

AVR device initialized and ready to accept instructions
Device signature = 1E 94 54 (AVR16LA14)
Reading 1 byte for fuse3/pincfg from input file 0x00
in 1 section [0, 0]
Writing 1 byte (0x00) to fuse3/pincfg, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

The remaining examples are almost the same as AVR64DD28, so they are omitted here. Be careful about the difference in the `-p` option, the fuse name, and the value.


## Troubleshooting

### Cannot program even after HV

* Confirm that J2 is set to the **Target** side.
* Confirm that SW5 is set to Auto or UPDI.  
  If it has already been set to Auto, change it to UPDI. Or, if the Serial Monitor is open in the Arduino IDE, retry after closing it.
* Confirm that the programmer is set to SerialUPDI in the Arduino IDE.
* Do not wait too long after pressing START before starting the programming operation.
* If the VDD indicator LEDs blink after pressing START, see “Error notification”.

### Target does not start or is unstable

* Check the SW2 and SW3 settings and ensure there is no double-powering from an external source.
* Check that GND is common.
* Re-check the orientation and pin mapping of J5 and J6.

### Cannot communicate with an ATtiny (J5)

* Check that the 10 kΩ pull-up resistor between UPDI_TGT and VDD_TGT has been added. See "Pull-up resistor for ATtiny (J5)".
* Check that SW2 is set to match the target voltage.

### Concern about the HV voltage

* Adjust R10, R11, and R12 so that the TP2 voltage is around 12 V (11.5 V to 12.5 V).
* Adjust D10 or D13 so that the TP3 voltage is around 7.5 V (Vdd + 2.0 V minimum, up to 8.5 V).
* For the first evaluation, use a bare chip or a minimal configuration and confirm that it works before connecting to the actual device.

## Circuit description

### 12 V generation circuit

A TPS61040 generates the 12 V rail. The IC can switch up to 400 mA, but this design only requires roughly 20 mA, so it is configured accordingly.

In the R10, R11, and R12 divider network, the ratio of the effective resistance of R10∥R11 to R12 is tuned to be close to 8.732 (= 12 / 1.233). We used the 470 kΩ, 10 MΩ, and 51 kΩ combination because it was the closest match among the 1% resistors available.

The output voltage can be estimated with the following equation:

$$
V_{out} = 1.233 \times \left(1 + \frac{R_{top}}{R_{bottom}}\right)
$$

Here, $R_{top}$ is the effective resistance of R10 and R11, and $R_{bottom}$ is R12. In practice, the divider ratio is adjusted close to 8.732 so that TP2 is about 12 V. R12 is selected from a range of 10 kΩ to 200 kΩ.

Example combinations:

| R10 | R11 | R12  | $V_{out}$ | Note |
|-----|-----|------|-----------|------|
|390 k | 10 M | 43 k | 12.00 | E24 series |
|470 k | 10 M | 51 k | 12.09 | E24 series |
|680 k |  1 M | 47 k | 11.85 | E6 series |
|680 k | 10 M | 75 k | 11.70 | E24 series |
|680 k | -    | 75 k | 12.41 | E24 series |
|390 k | -    | 43 k | 12.41 | E24 series |
|  1 M | 10 M |100 k | 12.44 | |

[`scripts/tps61040_resistors.py`](scripts/tps61040_resistors.py) was used to calculate the resistor values.

(A script for Rev. 2 is also kept for reference: [`scripts/mt3608_resistors.py`](scripts/mt3608_resistors.py))


### CH340K 3.3 V operation

When using CH340K at 3.3 V, the datasheet says to connect the V3 pin to the VCC pin. However, if no current is drawn from the V3 pin, it appears to work fine to connect only a 0.1 μF capacitor.

Reference: [Non-Compliant Use of CH340 V3 Pin: Deep Dive for Engineers](https://www.digikey.com/en/maker/blogs/2025/non-compliant-use-of-ch340-v3-pin-deep-dive-for-engineers)

### Automatic switching between UPDI mode and serial communication mode

As described above, the UPDI section is based on the circuit from [UPDI Adapter for AE-CH9102F (Rev. 3)](https://github.com/k-takata/PCB_UPDI_for_AE-CH9102F), which includes automatic mode switching using the RTS signal. In Rev. 4, SW5 can also fix the mode to UPDI or UART instead of using this automatic switching.

Switching is performed by taking advantage of the fact that RTS is active (low) during serial communication and inactive (high) during UPDI communication.

In general, a double-pole, double-throw (DPDT) switch is often used to switch between UPDI mode and serial communication mode. Here, the TxD line remains connected, allowing the mode to be selected with a single-pole, double-throw (SPDT) switch. Rev. 2 used a discrete-component implementation, while Rev. 3 uses a single-channel analog switch IC, 74LVC1G3157.

### VDD voltage indicator

The illumination of LEDs D8 and D9 indicates the VDD voltage of the target. At 3.3 V, only D9 (green) lights up. At 5.0 V, both D8 (red) and D9 (green) light up.
To reduce component count, the design uses only Zener diodes and resistors.
If you change the LEDs, adjust the Zener voltage and resistor values to match the LED forward voltages; otherwise, the LEDs will not light cleanly. Another point to consider is that 3.3 V makes the LED slightly dimmer than 5.0 V.

### UPDI high-voltage protection

#### ATtiny

The ATtiny (J5) UPDI data line receives a 12 V pulse, so it is necessary to protect the AVR Dx/Ex UPDI data line (UPDI_TGT), the ATtiny (U4) on this board, and the USB-to-serial converter chip (U1) from being exposed to that 12 V spike.
At the same time, because UPDI is a bidirectional interface, the circuit must pass normal communication while blocking only the 12 V pulse.

In this design, an N-ch MOSFET (Q3) protects against the 12 V pulse. This is effectively an application of the logic level shifter using an N-ch MOSFET.

Reference: [Logic Level Shifting Basics | DigiKey](https://www.digikey.com/en/blog/logic-level-shifting-basics)

In addition, D2 (or D11) and D4 are included to absorb high voltage in case Q3 fails.

#### AVR Dx/Ex

The AVR Dx/Ex (J6) RESET line receives a 7.5 V pulse, but outside the pulse period it only needs to receive VDD. Since communication is not required at that time, the circuit can be kept simple.

The design pulls the line up to VDD with R7 and blocks reverse current with D5.

### Pull-up resistor for ATtiny (J5)

The N-ch MOSFET level shifter (Q3) requires pull-up resistors on both sides. The ATtiny side (UPDI_TINY) is pulled up by the internal pull-up of the UPDI pin of the target. On the Rev. 4 board, the R6 resistor pulls up the UPDI_TGT side.

The resistor is pulled up to VDD_TGT, not to VDD, on purpose. The line follows the voltage of the target, so it works with a 3.3 V target or a target powered from an external source, and it does not back-power the target through its protection diodes while the board does not supply power. (When pulled up to VDD, VDD_TGT was raised to about 2 V while the target power was off.)

AVR Dx/Ex (J6) works without this resistor because the target pulls up the UPDI line by itself.

### High-speed serial communication (J3)

The datasheet of the CH340K recommends a 2 kΩ to 22 kΩ pull-up resistor for the RX pin of the MCU for communication above 120 kbps. The TXD pin of the CH340K is a weak-high output: its high level is held only by a built-in pull-up resistor of about 75 kΩ (and a built-in diode).

On the Rev. 4 board, a 10 kΩ resistor has been installed to pull TxD up to VDD (the supply of the CH340K). With this resistor, serial communication at 2 Mbps worked and writing to U4 was not affected. Note that a current of about 0.3 to 0.4 mA with 10 kΩ flows into the RX pin of the target through its protection diode while the target is not powered. A larger resistance (up to 22 kΩ) reduces it.

Do not pull TxD up to VDD_TGT (e.g., by adding a resistor between J3 pin 4 and pin 3). In testing, it prevented writing to U4 (with J2 set to FW). The cause is presumably as follows (inferred from the datasheet and the schematic, not verified by measurement). TxD is also connected to the UPDI line through D1 and R1. While U4 is being written, VDD_TGT is 0 V because Q4 is off, so the resistor pulls the weak-high TxD down to about 0.1 × VCC, which is practically low, and D1 pulls the UPDI line down.

### 3.3 V generation circuit

This board uses an AMS1117 (or LM1117) to generate 3.3 V. The AMS1117 datasheet recommends a 22 μF tantalum capacitor as the output capacitor, but an MLCC is used for the output capacitor (C2) in this design. Since the effective capacitance of an MLCC decreases with DC bias, a part rated for at least 10 V is used.

Because MLCCs have lower ESR than tantalum capacitors, they may cause the AMS1117 to oscillate, although no such behavior was observed in this case. If oscillation occurs, or if the USB connection is briefly dropped when the target power is turned on (e.g., when the START button is released), the following countermeasures may help. None of them has been tried on this board:

* Add a resistor of about 0.5 Ω in series with C2.
* Replace C2 with a tantalum capacitor.
* Replace U2 with a regulator that is stable with MLCCs.
  * Candidates: AP2114, LDL1117, AZ1117C, NCP1117, TLV1117LV


## Issues with DxCore 1.6.2

### Critical issue

The latest DxCore version at the time of writing (Sep. 2026), 1.6.2, had a critical problem that made it unusable with AVR DD-series devices.
Two issues exist: one causes an error that prevents programming, and the other sets the fuse incorrectly and disables the UPDI pin.

* [On 1.6.2 upload to AVR64DD14 fails with prog.py: error: unrecognized arguments · Issue #629 · SpenceKonde/DxCore](https://github.com/SpenceKonde/DxCore/issues/629)
* [Add missing zero-bit in SYSCFG0 for DD-chips by felias-fogg · Pull Request #638 · SpenceKonde/DxCore](https://github.com/SpenceKonde/DxCore/pull/638)

If only the first issue is fixed and programming is attempted, the second issue makes UPDI programming impossible. This project (and [the predecessor](https://github.com/k-takata/PCB_avr_dx_unbricker)) was created specifically to address this issue.

If both issues are fixed, AVR DD-series devices can work with DxCore 1.6.2.

Specifically, on Windows, move to `C:\Users\<USERNAME>\AppData\Local\Arduino15\packages\DxCore\hardware\megaavr\1.6.2` and change `boards.txt` as follows.

```diff
--- boards.txt.orig
+++ boards.txt
@@ -1209,7 +1209,7 @@
 avrdd.bootloader.wdttimeotbits=0000
 avrdd.bootloader.BODCFG=0b{bootloader.bodlevbits}{bootloader.bodmodebits}
 avrdd.bootloader.updipinbit=1
-avrdd.bootloader.SYSCFG0=0b110{bootloader.updipinbit}{bootloader.resetpinbit}0{bootloader.eesavebit}
+avrdd.bootloader.SYSCFG0=0b110{bootloader.updipinbit}{bootloader.resetpinbit}00{bootloader.eesavebit}
 avrdd.bootloader.SYSCFG1=0b000{bootloader.mviobits}{bootloader.sutbits}
 avrdd.bootloader.CODESIZE=0x00
 avrdd.bootloader.BOOTSIZE=0x01
@@ -1227,8 +1227,8 @@
 avrdd.upload.maximum_data_size=0
 # The maximum size and data size attributes are overridden by the selected chip. If you are avoiding specifying that somehow, there is no hope of anything working, so don't do that.
 # Each top-level entry supports at least a dozen parts with varying memory constraints.
-avrdd.program.serupdifuse5="-Ufuse5:w:{bootloader.SYSCFG0}:m"
-avrdd.program.avrdudefuse5=5:{bootloader.SYSCFG0}
+avrdd.program.avrdudefuse5="-Ufuse5:w:{bootloader.SYSCFG0}:m"
+avrdd.program.serupdifuse5=5:{bootloader.SYSCFG0}
 
 
 #----------------------------------------#
```

This fix is overwritten when you update or reinstall DxCore via the Board Manager, so you must reapply it in those cases.

If you need new functions in DxCore 1.6.x (for example, support for AVR DU series), use this workaround until a fixed release becomes available. If you don't need those new features, using DxCore 1.5.11 is recommended.

### Other issues

Besides the critical writing problem in DxCore 1.6.2, several additional issues have been found.

One of the most significant appears to be that `analogReference()` does not work, causing `analogRead()` to fail. See [fix analogReference() by wke67 · Pull Request #643 · SpenceKonde/DxCore](https://github.com/SpenceKonde/DxCore/pull/643) for details.


## History

### Rev. 4

The following changes were made in Rev. 4:

* Added a pull-up resistor (R6) to the UPDI_TGT side of Q3. (For ATtiny)
* Changed C2 from 10 μF to 22 μF. (To fix the issue that the USB connection may be dropped at 3.3 V.)
* Added R20 to support high-speed serial communication.
* Added an HV indicator (D14).
* Added a communication mode switch (SW5).
* Revised the GND pattern around TPS61040.

### Rev. 3

The following changes were made in Rev. 3:

* Replaced the step-up converter from MT3608L to TPS61040. (JLCPCB's Promotional Extended part)
* Replaced the analog switch circuit from the discrete parts with the 74LVC1G3157.

Known issues:

* The UPDI_TGT side of Q3 has no pull-up resistor. To communicate with an ATtiny, add a 10 kΩ resistor between UPDI_TGT and VDD_TGT. Solder it between the anode of D4 (pin 2, the UPDI_TGT side) and pin 3 of Q4 (VDD_TGT). See "Pull-up resistor for ATtiny (J5)".
* At 3.3 V, the USB connection may be dropped for a moment when the target power is turned on. Change C2 from 10 μF to 22 μF (an MLCC of 1608M size rated at 10 V was verified). See "3.3 V generation circuit".

Optional modification: to support high-speed serial communication, add a 10 kΩ resistor between pin 1 of Q3 (VDD) and the cathode of D1 (TxD). See "High-speed serial communication (J3)".

### Rev. 2

The following changes were made in Rev. 2:

* Switched the diodes, resistors, and capacitors used on the PCBA to surface-mount components.  
  (Through-hole parts are intended to be mounted by hand.)
* Replaced the step-up converter from MC34063A to MT3608L to reduce the component count.
* Reduced the PCB size to 75%.

## Finished product

Rev. 1:  
[![Finished product Rev. 1](images/unbricker-thumb.jpg)](images/unbricker.jpg)

Rev. 2:  
[![Finished product Rev. 2](images/unbricker-rev2-thumb.jpg)](images/unbricker-rev2.jpg)

Rev. 3:  
[![Finished product Rev. 3](images/unbricker-rev3-thumb.jpg)](images/unbricker-rev3.jpg)

Rev. 4:  
[![Finished product Rev. 4](images/unbricker-rev4-thumb.jpg)](images/unbricker-rev4.jpg)

## License

CC0

## Reference projects

Links to related projects and reference information for HV UPDI programming.

### ATtiny only

There are many projects that support 12 V HV programming. The following are a few examples. (However, not many projects enforce the required timing to apply the HV pulse within the allowed time window after POR. Someone calls it Power Cycle HV (PCHV).)

* [todopapa/UPDI_HV_WRITER-w-RESET: This is a new AVR ATTINY series UPDI programmer with HV pulse injection avility on power on reset timing.](https://github.com/todopapa/UPDI_HV_WRITER-w-RESET)
* [DIY Arduino Nano HV UPDI Programmer - Electronics-Lab](https://www.electronics-lab.com/diy-arduino-nano-hv-updi-programmer/)
* [UPDI HVP のための 12V を得る方法の試行 | シャポログ](https://blog.shapoco.net/2025/0308-updi-hvp-with-ae-ch340e/)
* [Dlloydev/Updi-Key: This DIY open source hardware connects inline with any UPDI programmer to provide a HV UPDI programming solution for tinyAVR® 0/1/2 series MCUs. Compatible with UPDI programmers that operate with jtag2updi, avrdude, pyupdi, MPLAB X IDE, MPLAB X IPE, PlatformIO and Arduino IDE using any target voltage from 3 to 5V.](https://github.com/Dlloydev/Updi-Key)
* [Create a 12V version of microUPDI · Issue #3 · MCUdude/microUPDI](https://github.com/MCUdude/microUPDI/issues/3)
* [UPDI High-Voltage programmer](https://avdweb.nl/arduino/attiny3217/hv-programming) -- Simple UPDI high voltage pulse generator

### ATtiny / AVR Dx/Ex both supported

* [\[MULTIX UPDI4AVR Programmer\] modernAVR世代専用HV対応プログラム書込器 | 朝日薫 / K.Sato](https://askn37.github.io/product/UPDI4AVR/)
* [PICerFT](http://einstlab.web.fc2.com/PICerFT/PICerFT.html)

### Others

* [IMPLEMENTING UPDI FROM SCRATCH – www.CodeRancher.Us](https://www.coderancher.us/series/implementing-updi-from-scratch/) -- Detailed explanation of UPDI
