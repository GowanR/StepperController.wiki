# Stepper Driver Carrier Boards

The KiP 3.3 board is compatible with all stepper driver carrier boards with a pinout similar to A4988 driver carriers. [Pololu](https://www.pololu.com/category/120/stepper-motor-drivers) has a great selection of well documented high quality stepper driver options. 

This is the pinout of the A4988 stepper driver module, this is how the carrier slots on the KiP 3.3 PCB are configured.
![](https://a.pololu-files.com/picture/0J10073.600.jpg?75d9ca5bb2e095e5c5f64350019e1b81)



## Best Practices

The carrier boards typically have a trim potentiometer that serves as a current limiting adjuster. Especially when the board is powered, *do not use conductive drivers to adjust the current trim pot.* This can cause a short and damage the carrier board. Use ceramic screwdrivers in order to adjust the trim pot. Don't use the ceramic screwdrivers for anything outside of these adjustments because they're very fragile.

<img src="https://i.imgur.com/0yWs5WT.png" height="250" /> <img src="https://i.imgur.com/TZG8pAA.png" height="250"/>
