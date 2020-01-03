# Controlling Motors With Board Wrapper

The following is a quick example of using the `KiP33.h` wrapper. In the code, an instance called `board` is created with `KiP33 board = KiP33();`. The constructor doesn't take any arguments because the pins of all of the motors are already known and defined in `KiP33.h`. All of the motors are enabled using the `enableAllMotors()` method. All motors are given a micro-step resolution of half step with, `configureMicroStepAllMotors(2)` in `setup()`. This code doesn't do anything but set up a structure for how to interact with `KiP33.h`.

```C++
#include <KiP33.h>

unsigned long lastTime;
unsigned long dt;

KiP33 board = KiP33();
void setup() {
  board.enableAllMotors();
  board.configureMicroStepAllMotors(2); // configure to half step
}


void loop() {
  lastTime = micros();
  board.update(dt); // all motors updated in this call
  dt = micros() - lastTime;
}
```

Now let's get some motors to move. In this example, let's move the motor connected to `Stepper0` on the PCB at a speed of 20 RPM continuously and move the motor connected to `Stepper1` to a position of 10.5 revolutions traveling at a speed of 15 RPM. The third motor, the one connected to `Stepper2` will be disabled and put to sleep.

```C++
#include <KiP33.h>

unsigned long lastTime;
unsigned long dt;

KiP33 board = KiP33();
void setup() {
  board.motor0.setSpeedMode();
  board.motor0.setSpeed(20); // set speed of motor0 to be 20 RPM

  board.motor1.setPositionMode();
  board.motor1.setSpeed(15); // set traversal sleep of motor1 to be 15 RPM
  board.motor1.setPosition(10.5); // set position setpoint of motor1 to be 10.5 revolutions

  board.motor2.setSleepOnDisable(true); // set motor2 to sleep when disabled
  board.motor2.disable(); // disable motor2
}


void loop() {
  lastTime = micros();
  board.update(dt);
  dt = micros() - lastTime;
}
```

In essence, `KiP33.h` is a wrapper and grouping for `StepperController.h` instances that are configured for KiP board rev 3.3. This means that all of the functions outlined in the [functions documentation](https://github.com/GowanR/StepperController/wiki/StepperController-Public-Functions-Overview) and all of the [StepperController examples](https://github.com/GowanR/StepperController/wiki/StepperController-By-Example) are applicable to this wrapper.