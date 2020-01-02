# Introduction to Stepper Motors

This section is intended for individuals who are unfamiliar with stepper motors and how they operate. This information is not pertinent to using the stepper controller firmware.

## Important Considerations:

This board is designed for four wire stepper motor with two stator phases. These are typically found in NEMA enclosures and are common in 3D printers, cnc machines, etc. This implementation of the board has no built in step loss detection or feedback control.

Make sure the power requirements for the stepper motors can be satisfied with the battery or power supply used. If you use micro-stepping, make sure to account for the phase current for the two phases to be drawn simultaneously. For example, if you were to have three [stepper motors](https://www.omc-stepperonline.com/nema-17-stepper-motor/nema-17-bipolar-45ncm-63-74oz-in-1-5a-42x42x39mm-4-wires-w-1m-cable-and-connector.html) that each have a 1.5 Amp phase current with each motor configured to use micro-stepping, then you would need `1.5 Amps per phase * 2 phases per motor * 3 motors = 9 Amps.` This is the theoretical current draw and you'd likely be able to get away with lower or may wish to have a factor of safety and have more than enough current available. Be aware that if you run into brownouts during motor operation, the first thing to check is that there is enough current being supplied to the board. In addition to power consumption, make sure the motor is rated for the 12v supply. Although this is much less important than current consumption, a quick look at the motor data sheet to make sure 12 volts is allowable won't hurt.

Be sure that the stepper motor driver carrier board is carrying a stepper driver ic that will work with the stepper motor current consumption, stepper motor voltage, and the logic level of the board. The KiP board is based on the Atmega2560 which is 5v logic. *Double check that the carrier board is compatible with 5v logic.*

The stepper motor connectors are located adjacent to the stepper driver carrier slots on the board. Each duo of pins on this connector is phase and is labeled as *2B, 2A, 1A, 1B* with 2B and 2A belonging to phase 2 of the stepper motor. If you experience jittery behavior of the stepper motor, this is most likely due to either an intermittent connection on the screw terminal, or a configured order of phase wiring. [This video](https://www.youtube.com/watch?v=S0pGKgos498) can help determine which phase each wire belongs to on the motor.



## Good introduction videos:

[![](https://i.imgur.com/TatRxbZ.jpg)](https://www.youtube.com/watch?v=bkqoKWP4Oy4)

[![](https://img.youtube.com/vi/eyqwLiowZiU/0.jpg)](https://www.youtube.com/watch?v=eyqwLiowZiU)