## 7.1 DC MOTOR SIZING
>_The purpose of DC motor is to rotate the wheels._

**Outer radius of wheel**=1.75cm,**Height**=1.5cm 

**Inner radius of wheel**=0.5cm, **Height**=1cm 

**Volume of wheel**=3.14 x {(1.75^ 2) x 1.5-(0.5^ 2) x 1}  =13.63cm^3 

**Density of rubber**=1.522g/cm^ 3 

**Mass of Wheel=Volume x Density**=20.7591g=0.020759kg 

**Acceleration due to gravity**= 9.8m/s^2 

**Force**=Mass x Acceleration

**F**=0.020759 x 9.8=0.2034N 

r=0.0175m 

**Torque=Force x Radius** =0.2034 x 0.0175=0.00356Nm=0.0356kgcm 

**FOS=2**

**Required torque**=T x FOS=0.021 x 2=0.0712kgcm 

>_Thus, we need a DC motor of 1000 rpm_

                              

## 7.2 SERVO MOTOR SIZING 

>_It is used for the rotation of arm, shoulder of robotic arm and turning and opening the gripper._

**length**=10cm **breadth**=4cm **height**=3cm 

**Volume**=l x b x h= (15*4*3) -(14.5*3.5*2.5) =180-126.875=53.125cm^3 

**Density of acrylic sheet**=1.185g/cm^2 

**Mass of parts=Density*Volume**=63.9531g=0.06295kg 
**Acceleration due to gravity**=9.8m/s^2 

**Force=Mass x Acceleration**=0.06295 x 9.8 

**F**=0.61694N 

l=15cm=0.15m 

**Torque=F x l** =0.61694 x 0.15=0.09254Nm=0.9254kgcm 

**FOS=1.5**

**Required Torque**=T x FOS=0.9254*1.5=1.388116kgcm 

>>>_Thus, we require a Tower Pro SG-90 servo motor._

## 7.3 POWER CALCULATIONS
|SL NO|COMPONENTS|CAPACITY|QUANTITY|TOTAL CAPACITY|
|-----|----------|--------|--------|--------------|
|1      |Arduino Uno|	5V,100mA|	1|	100mA|
|2	|Breadboard |	5V,100mA|	1|	100mA|
|3	|DC motor   |	12V,300mA|	2|	600mA|
|4	|LED|	5V,30mA|	1|	30mA|
|5	|IR Sensor|	5V,5mA|	1|	5mA|
|6	|Buzzer	|12V,20mA|	1|	20mA|
|7	|Servo motor|	5V,650mA|	4|	2600mA|

## 7.4 TOTAL RATING
|VOLTAGE RATING|CURRENT RATING|CURRENT RATING INCLUDING FOS|
|--------------|--------------|----------------------------|
|5V|2835mA|3402mA|
|12V|620mA|744mA|
>_The final current rating is found by multiplying the current rating with FOS = 1.2_

_## Therefore we require two adapters for our course project._
### Adapter 1: 5V, 4A
### Adapter 2:12V, 1A

