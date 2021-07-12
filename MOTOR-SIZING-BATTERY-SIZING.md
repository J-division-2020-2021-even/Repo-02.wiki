## 7.1 DC MOTOR SIZING
>_The purpose of DC motor is to rotate the wheels._

**Outer radius of wheel**=1.75cm,**Height**=1.5cm 

**Inner radius of wheel**=0.5cm, **Height**=1cm 

**Volume of wheel**=3.14*{(1.75^ 2) *1.5-(0.5^ 2) *1}  =13.63cm^3 

**Density of rubber**=1.522g/cm^ 3 

**Mass of Wheel=Volume*Density**=20.7591g=0.020759kg 

**Acceleration due to gravity**= 9.8m/s^2 

**Force**=Mass*Acceleration

**F**=0.020759*9.8=0.2034N 

r=0.0175m 

**Torque=Force*Radius** =0.2034*0.0175=0.00356Nm=0.0356kgcm 

**FOS=2**

**Required torque**=T*FOS=0.021*2=0.0712kgcm 

>_Thus, we need a DC motor of 1000 rpm_

                              

## 7.2 SERVO MOTOR SIZING 

>_It is used for the rotation of arm, shoulder of robotic arm and turning and opening the gripper._

**length**=10cm **breadth**=4cm **height**=3cm 

**Volume**=l*b*h= (10*4*3) -(9.5*3.5*2.5) =120-83.125=36.875cm^3 

**Density of acrylic sheet**=1.185g/cm^2 

**Mass of parts=Density*Volume**=43.6968g=0.0436kg 

**Acceleration due to gravity**=9.8m/s^2 

**Force=Mass*Acceleration**=0.04369*9.8 

**F**=0.4281N 

l=10cm=0.1m 

**Torque=F*l** =0.4281*0.1=0.0428Nm=0.428kgcm 

**FOS=2**

**Required Torque**=T*FOS=*2=0.428*2=0.856kgcm 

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

