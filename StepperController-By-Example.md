# StepperController By Example


## Position Control Example

In the following example, the motor being controlled by stepper driver with direction pin 4, step pin 3, and sleep pin 5 will rotate for 5.125 revolutions are a speed of 200 RPM. It's important to keep in mind that although the controller behavior is defined by the methods being called in `setup()`, the same methods can be used in `loop()` and other functions that have access to the StepperController instance `motor0`. This allows the controller to change the speed, position, and state of the motor dynamically and in response to things like sensors or data coming from a system bus.

```C++
#include <StepperController.h>


#define DIR 4
#define STEP 3
#define SLEEP 5

unsigned long lastTime;
unsigned long dt;

StepperController motor0(STEP, DIR, SLEEP); // instantiate motor0 as a StepperController with the given pins 

void setup() {
    motor0.setPositionMode(); // set the motor to operate in position mode.
    motor0.setSpeed(200); // set the speed of the motor to 200 RPM, sign doesn't matter for position control.
    motor0.setPosition( 5.125 ); // set the motor to turn to 5.125 revolutions.
}


void loop() {
  lastTime = micros();
  motor0.update(dt); // update StepperController instance each loop
  // other arduino code goes here
  dt = micros() - lastTime;
}
```

***

## Speed Control Example

The following example will set the speed of the motor to 100 RPM in the positive direction. The motor will keep turning continuously until either the motor or MCU lose power.

```C++
#include <StepperController.h>


#define DIR 4
#define STEP 3
#define SLEEP 5

unsigned long lastTime;
unsigned long dt;

StepperController motor0(STEP, DIR, SLEEP); // instantiate motor0 as a StepperController with the given pins 

void setup() {
    motor0.setSpeedMode(); // set the motor to operate in position mode.
    motor0.setSpeed(100); // set the speed of the motor to 100 RPM in the positive direction.
}


void loop() {
  lastTime = micros();
  motor0.update(dt); // update StepperController instance each loop
  // other arduino code goes here
  dt = micros() - lastTime;
}
```

***

## Simple Variable Speed Control Over I2C Bus Example

This example illustrates how to use the common [Wire](https://www.arduino.cc/en/reference/wire) library to use bytes read from the bus to set the motor speed. This would allow a master on the bus to write bytes to the MCU's address in order to adjust the speed of the motor. It can be easily imagined that more complex packet structures could control the other aspects of the motor state over the bus.

```C++
#include <Wire.h>
#include <StepperController.h>

#define DIR 4
#define STEP 3
#define SLEEP 5

unsigned long lastTime;
unsigned long dt;

StepperController motor0(STEP, DIR, SLEEP); // instantiate motor0 as a StepperController with the given pins 

void setup() {
  Wire.begin(0x8); // connect to i2c bus with address 0x8.
  Wire.onReceive(receiveEvent); // register receive event function
  motor0.setSpeedMode(); // set the motor to operate in position mode.
  motor0.setSpeed(0); // set the speed of the motor to zero so the rotor is stationary.
}

void loop() {
  lastTime = micros();
  motor0.update(dt); // update StepperController instance each loop
  // other arduino code goes here
  dt = micros() - lastTime;
}

void receiveEvent(int howMany) {
  while (Wire.available()) { // loop through all but the last
    char c = Wire.read(); // receive byte as a character
    motor0.setSpeed((int)c); // set the motor speed to char cast as int
  }
}
```

***