# KiP 3.3 Firmware Usage

The most streamlined way of interfacing with the KiP rev 3.3 board is through the use of the `KiP33.h` wrapper class. This class configures all three motors' pins on the board and gives an instance of `StepperController` for each stepper driver carrier slot on the board. This includes configuring the micro-step pins for each driver. `KiP33.h` also contains a couple of helpful group functions in order to be able to cleanly manage all three motors at once. 


## Public Resources of `KiP33.h`

### `StepperController motor0;`
Givens complete access to the `motor0` object which controls the driver in the "Stepper0" slot on the PCB.

### `StepperController motor1;`
Givens complete access to the `motor1` object which controls the driver in the "Stepper1" slot on the PCB.

### `StepperController motor2;`
Givens complete access to the `motor2` object which controls the driver in the "Stepper2" slot on the PCB.
       
### `void configureMicroStepAllMotors(int microstepsPerStep);`
This function will set the micro-step resolution for all three motors to be the parameter passed as `microstepsPerStep`.

### `void enableAllMotors();`
This function will enable all three motors.

### `void disableAllMotors();`
This function will disable all three motors.

### `void update(unsigned long dt);`
This function updates the delta time stamp for all three motors.