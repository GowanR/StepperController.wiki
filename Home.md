# Introduction

This document outlines the operation of the stepper controller library with a focus on using it with the "KiP 3.3" stepper controller board developed by The Luminosity Lab. 

The KiP 3.3 board is based on the [Microchip ATMega2560 ](https://www.microchip.com/wwwproducts/en/ATmega2560) MCU in which controls three stepper driver module carrier boards. Any A4988 style stepper driver carrier board is compatible with the KiP board. This includes all of the most common stepper driver carrier boards used in hobby grade 3D printers.

The board features a direct interface with a Raspberry pi by way of i2c bus. The Raspberry pi header powers the pi and connects the i2c bus to the board's bus with a voltage level shifter due to the 3.3v logic on the ARM on the pi compared to the 5v logic of the AVR chip.

## KiP 3.3 Board features:

- Atmega 2560 with on board micro-usb serial programmer
- Three stepper motor driver carriers
- 12v barrel jack power input
- Voltage breakout pins for 5v and 3.3v
- Four analog IO pins broken out for PWM cables
- Four Digital IO pins broken out for PWM cables
- Five additional Digital IO pins outside of PWM orientation
- One exposed 3.3v I2C bus
- One exposed 5v I2c bus
- Raspberry pi header breakout

![](https://i.imgur.com/ULxmpPJ.png)


### Tested Stepper Driver Carrier Modules:


| Driver Carrier | Tested | Confirmed Logic Voltage   |
|----------------|--------|---------------------------|
| A4988 (USA)    | ✔️      | 3.3-5v                    |
| A4988 (China)  | ✔️     | 5v (not stable with 3.3v) |
| DRV8834        | ✔️      | 3.3-5v                    |
| DRV8825        | ✔️      | 3.3-5v                    |



### All of the following driver carrier boards should work with the KiP board with minimal reconfiguration:
[![](https://i.imgur.com/0pysXjO.png)](https://www.pololu.com/category/120/stepper-motor-drivers)


***