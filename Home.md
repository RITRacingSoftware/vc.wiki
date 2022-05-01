# **Important**
We thought it would be funny to nickname the VC the "TurboCharger". It was not that funny. But that's why some documents related to this say "Turbo" on them.

# What does the Vehicle Controller do?
The Vehicle Controller (VC) is an stm32 microcontroller on the shutdown circuit that acts as the throttle of the car. The VC also controls the start button and ready-to-drive sequence. Some controls related safety checks required by the competition rules are also performed by the VC.

## Accelerator Control
There are two linear potentiometers built into the accelerator pedal of the car. A linear potentiometer is rod that moves within a casing (like a telescope). The device has three wire connections: power, ground, and signal. The voltage on the signal line changes proportionally with the distance the rod has telescoped out of the casing. These sensors are attached to the accelerator pedal such that they move with the pedal through their whole range. This means the voltage on the signal line is proportional to the accelerator pedal position. The two potentiometer signal lines are connected to two ADC (Analog to Digital Converter) inputs on the stm32 microcontroller. We'll refer to these potentiometers as accelerator position sensors.

The VC's main task is, in real time, reading the accelerator position sensors and requesting torque from the motor controller accordingly. At a rate of 100Hz, the VC reads the pedal position using the ADC, inputs this position into a function to determine how much torque to request, and sends a CAN message requesting this torque to the motor controller (this is very simplified, there are more intermediate steps and safety checks).

The VC 

## Accelerator/Brake Safety Checks

## Ready-to-Drive Sequence

## Shutdown Circuit Monitoring

## Dashboard Input Support