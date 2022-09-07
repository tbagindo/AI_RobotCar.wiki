**#ApaITU RobotCar Project**

[AI_RobotCar - Project docummentation video on Youtube](https://youtu.be/k_bK3uan1CA)

this project just getting to initial state, we create Arduino based RC 4WD car with following spesification :

motor controller L298n H-Bridge dual motor controller and 4 yellow DC motor, the powering using ncr18650 ex notebook battery in 2s configuration.
the car unit controlled by Arduino mega and transmitter site by Arduino nano with single joystick module.

to communicate between transmitter and receiver we use nrf24L01 module to passing analog input from joystick to the arduino Mega.

The project basicly to introduce object orianted programming in arduino environment.

we have 2 class 
* AI_Motor
* AI_RobotCar

the AI_Motor class handle parameter and controling each motor movement such as 
pinA - L298n : inputA
pinB - L298n : inputB
pinEN - L298 : EN pin

the input pin A & B responsible for polaritation of the Motor Coil, by alternating the state we could control direction, for example if pinA HIGH and pinB LOW we could have forward direction in opposite the reverse rotataion.

the pinEN responsible for speed control, hence pwm signal came out from arduino digital i/o we could control the speed, as we know the speed of DC Motor analog to the Voltage, of couse we have to analize the minimum voltage where the DC Motor start moving for example 3V for 9V rated motor. we could calculate the ouput pwm from 33% duty cycle to 100%. 

the second class AI_RobotCar will use 2 object created from AI_Motor which is _mL and mR stand for motor Left and motor Right, we are not controlling all 4 motor individually, instead 2 motor on each side will be connected parallel, in future we called it mL and mR. 
we have void function callled AI_RobotCar::control(int x, int y)

The value of x and y are the joystick position on arduino Nano transferred over nRF24L01 module. The Y Axis responsible foe the speed : 
0 - midpoint : reverse rotation
midpoint : stop
midpoint-1023 : forward rotation

the X Axis responsible for direction control, we have 5 scenario : 
- rotateLeft : 0-threshold
- turnLeft : threshold - midpoint
- straight : midpoint
- turnRight : midpoint - (max-threshold)
- rotateRight : (max-threshold) - max

rotate well be easy we just reverse the motor direction on corespondace position, for example rotate left : the left motor direction will be reverse
turning movement accomplished by decreasing the speed on coresponce motor position, for example turn left, we decrease the left motor to create left curve movement.




to use the AI_RobotCar library, just download the AI_RobotCar folder, copy to arduinoIDE library folder, restart the arduinoIDE and open example sketch  under AI_RobotCar library.

there are 2 sketch first one for Arduino nano transmitter, edit the 
1. joystick analogPin for X and Y Axis (ie A0 and A1)
1. set the CE and CNS pin for nRF24L01
1. you will need RF24 library, you could install from arduinoIDE manage libary menu

the second sketch is for Car unit Arduino Mega, you could use Arduino Uno as well, as it only use 6 digital IO for Motor Controller and 5 IO for nRF24L01 SPI communication, but if you will upgrade the project for autonomous mode, extra i/o will be necessary for ultrasonic sensor as well obstacle detection. That is the reason we use arduino Mega



TODO : 
* schematic
* detailed docummentation




