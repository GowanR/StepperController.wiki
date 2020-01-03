# StepperController.h

***

### `StepperController(unsigned short stepPin, unsigned short directionPin, unsigned short sleepPin)`
Constructs a new stepper motor that will utilize the provided pins for pulsing.

***

### `void configureMicroSteppingPins(unsigned short MS1, unsigned short MS2, unsigned short MS3);`
This will configure and set micro-stepping pins for the driver. If this function is never called, micro-stepping will be disabled.

***

### `void step();` 
This causes the motor to take a step in the set micro-stepping increment. The default increment is full step.

***

### `void update(unsigned long dt);`
This function must be called for each motor that needs to stay up to date and enabled in each loop that the MCU makes. `dt` is the "time delta" in microseconds that elapsed during the previous loop.

***

### `void tare();`
Force sets the current position of the motor as zero. The motor will not servo to position zero, it will consider it's current state zero regardless of previous state. 

***

### `void enable();`
Enables the StepperController instance to make pulses and physically move the motor. This is equivalent to making the motor physically mutable by the instance.

***

### `void disable();`
Disables the StepperController instance from making pulses and physically movement of the motor. This is equivalent to making the motor physically immutable by the instance. The motor still updates and retains state. It will resume operation when enabled.

***

### `void setJogMode();`
Puts motor instance into a jogging state where commands are given as positional increments and speeds to change motor position.

***

### `void setSpeedMode();`
Puts motor instance into a "speed" state where the motor will turn at the given speed continuously. "Speed" in this case is angular velocity and the controller will retain direction of rotation given by the sigh of the speed setpoint.

***

### `void setPositionMode();`
Puts motor instance into a positional servo state where the motor will move to the command positions at the given motor speed.

***

### `void setProfileMode();`
Puts motor instance into a motion profiling state where the motor will conduct motion defined by motion profiles. *This feature is not functional*

***

### `void setSpeed(float speed);`
Sets the desired speed of the motor instance (motor speed setpoint). The speed parameter has units Revolitions Per Minute (RPM) and is in floating point precision. This speed definition applies to jogging, speed, and position control.

***

### `void setPosition(float setpoint);`
Sets the target position of the motor. `setpoint` parameter has floating point precision and units of revolutions. (1 revolution = 360 degrees = 2pi radians) The motor will only servo to this position if it's in position mode.

***

### `void setJog(float rotations);`
This function will jog the motor target position by the number of specified revolutions given by the floating point parameter `rotations`. Jogging functions similarly to position mode except it takes relative increments instead of absolute positioning.

***

### `void setRange(float min, float max);`
This sets software defined stops for the motor. It bounds the position of the motor to be within [min, max] when in all modes. The parameters are in revolutions and include sign for direction of boundary. If both the min and max of the range are zero, the range will be ignored and the range of operation will be infinite. 

***

### `float getSpeed();`
This will return the current setpoint speed of the motor. Theoretical speeds are not guaranteed without external sensor reference.

***

### `float getPosition();`
This will return the current position of the motor in revolutions.

***

### `void setSlave(StepperController &motor);`
This allows a second motor to be set as a slave to the motor instance that calls the function. This means that the motor instance reference passed to this method will take steps in at the same time as the master instance and in the same direction. This will disable the slave motor from being controlled outside of the scope of the master. If the slave controller instance is inverted, it will retain that property even when being controlled by a master instance.

***

### `void clearSlave();`
This will clear the slave from being controlled by the master controller instance. Frees slave by enabling the slave StepperController instance.

***

### `void invert();`
Inverts the rotation direction of the motor instance. If the motor direction is inverted twice, the resulting direction will be the original direction. This is useful when the motor's stator phases are not consistently wired to the stepper driver board.

***

### `void reverse();`
Reverses the direction of the motor to be the opposite direction of the hardwired direction. This function can be called multiple times and the resulting direction will always be the same.

***

### `void setStepsPerRevolution(int steps);`
This sets the number of steps per revolution that the stepper motor has in full step configuration. Most stepper motors have 200 steps per revolution.

***

### `int getMode();`
Returns the current mode of the motor instance. The int return corresponds to the private `Mode` enumeration definition of modes. Mode 0 is speed mode, 1 is jog mode, 2 is position mode, 3 is profile mode.

***

### `void setSleepOnDisable(bool sleep);`
Sets the disable behavior of the motor. If `sleep` parameter is configured as true, when the motor is disabled, there will not be any current applied to the stater phases making the motor free to rotate without any holding torque. This reduces current draw of the motor significantly at the expense of holding torque. 

***

### `void setStepControlMode(StepControlMode mode);`
This sets the controller instance micro-stepping configuration. This will move the controller into the micro-step increment for tracking regardless of if there are micro-stepping pins set.

***

### `float getPositionSetpoint();`
Returns the current position setpoint of the stepper controller with units revolutions. This setpoint is only used in jogging and position modes.

***

### `bool isInPosition();`
Returns true if the position setpoint is equal to the current theoretical position of the motor. If these are not equal, returns false.

***
