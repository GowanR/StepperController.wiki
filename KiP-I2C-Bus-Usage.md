# Utilizing the I2C System Bus

One of the most powerful aspects of the KiP board's design is the available integration of a Raspberry pi with the AVR chip that drives the stepper motors. Although the Raspberry pi has GPIO pins at it's disposal, it's not a good idea to try to run the motors or digital inputs and outputs with them because the pi is not a running real time operating system. This means the kernel will interrupt processes that may be critical to the stability of the motion control and it may even act as a detriment to the safety of the physical system if the pi was controlling the motors directly. Although the KiP board is very powerful without the raspberry pi, adding it to the system opens up a lot of doors. The KiP board can support both the smaller Raspberry Pi Zero & Zero W, as well as the larger Raspberry Pi 3 Model B as shown in the image below.

![](https://i.imgur.com/V8y4oeH.png)

When a pi is connected to the KiP board via the designated header, it will supply the pi with the required 5v to power pi, as well as connect the SDA and SCL pins to the 3.3v side of the i2c bus. KiP 3.3 features a logic-level shifter between the 3.3v logic of the pi and the 5v logic of the Atmega2560 chip these are also broken out on the side of the board to allow the addition of other external i2c addressable components.

The addition of the Raspberry Pi into the system allows the system to connect to 2.4GHz networks (5GHz with Pi3B), Bluetooth bands, process images, databases, and other limitless possibilities with a Linux single board computer and the internet. This makes the KiP 3.3 board a powerful IOT candidate when it has a Raspberry Pi.

## I2C Bus Communications


In order for the Raspberry Pi to communicate with the Atemga2560, the system's I2C bus must be used. This can be accomplished with a handful of tools on the pi end. [WiringPi](http://wiringpi.com/) contains various [i2c tools](http://wiringpi.com/reference/i2c-library/) including a C library for working with i2c. The common [i2cdetect](https://linux.die.net/man/8/i2cdetect) tool for scanning used addresses on the bus is useful for recognizing slave devices like our Atmega2560. 

#### Useful resources on the Pi side:
* [Adafruit's i2c configuration guide](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c)
* [Sparkfun's SPI & I2C Tutorial](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial/all)
* [SMBus2 for I2C with Python](https://pypi.org/project/smbus2/)
* [i2c-bus nodejs module](https://www.npmjs.com/package/i2c-bus)
* [WiringPi I2C Library](http://wiringpi.com/reference/i2c-library/)
* [Linux Driver I2C and SMBus Api](https://www.kernel.org/doc/html/v4.14/driver-api/i2c.html)
* [Interfacing with I2C Devices](https://elinux.org/Interfacing_with_I2C_Devices)


#### Useful resources on Arduino side:
* [Wire Library Reference](https://www.arduino.cc/en/reference/wire)
* [How To Mechatronics on I2C](https://howtomechatronics.com/tutorials/arduino/how-i2c-communication-works-and-how-to-use-it-with-arduino/)
* [Circuit Digest I2C Arduino Tutorial](https://circuitdigest.com/microcontroller-projects/arduino-i2c-tutorial-communication-between-two-arduino)

#### General Resources
* [I2C Wikipedia](https://en.wikipedia.org/wiki/I%C2%B2C)
* [I2C overview/tutorial](https://www.best-microcontroller-projects.com/i2c-tutorial.html)
* [VIDEO: Electronic Basics #19: I2C and how to use it](https://www.youtube.com/watch?v=_fgWQ3TIhyE)