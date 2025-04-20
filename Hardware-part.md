Comments: 

**Camera part**
The reason for choosing the Raspberry Pi camera V3 wide range version is to better capture the face image using higher FOV. The distance between the face and camera could be really close so that the camera V2 with a range of 60 degree could not work when doing the fatigue detection.

**Motor part**
In this project, two motors are used: MG90S and 2BYJ-48 stepper motor. The team first try to use the 2BYJ-48 stepper motor to do the angle retainer but found it moves slower than expected. For a better real time performance, the team use MG90S to replace it. However, the MG90S motor could only turn 180 degree which makes it not suitable for mode changing. So, the final plan in the project is to combine the two motors: MG90S for angle retainer and 2BYJ-48 for mode changing.

**Sensor part**
In this project, we use MPU6050 for monitoring acceleration, angle and temperature. It has an integrated DMP module for real-time processing of accelerometer and gyroscope data. The MPU6050 uses the I2C interface for communication. Its range is configurable to suit different application scenarios. Combined with filtering algorithms to improve its accuracy.
