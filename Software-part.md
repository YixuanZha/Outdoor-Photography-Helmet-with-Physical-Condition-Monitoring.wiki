## Motor-Based Actuation: Mode Switching and Angle Retention
### 1.  Servo Motor (MG90S) – Real-Time Angle Retainer
The MG90S servo motor is responsible for maintaining a stable camera angle relative to the user's head orientation.\
Mode Behavior: 
  * Normal Mode: the servo dynamically adjusts its position based on the roll angle.
  * FatigueDetection Mode: the servo locks at a fixed center angle to ensure stability for facial analysis.

Control logic:\
The servo is controlled via PWM using the MG90S_setting class.\
The controller updates the servo position with each new sensor reading through a callback mechanism.

### 2. Stepper Motor (28BYJ-48) – Mode Switching Mechanism
The Stepper motor is used to change the mode between Normal Mode and FatigueDetection Mode.
Control logic:
Stepper motor must need step delay when rotating, in order to achieve real-time event drive, so use timer to achieve the effect of delay. It is worth noting that in the use of timer should pay attention to the start and stop in the need to join the mutual exclusion lock, in order to prevent the deadlock situation.