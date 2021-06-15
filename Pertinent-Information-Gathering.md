# **Need Statement**


### A soap manufacturing industry requires a robot to simply pick and place soaps which is to be controlled by a mobile phone app to simplify their work and for their conveince.

![](https://sastrarobotics.com/wp-content/uploads/2017/11/Pick-and-Place_Robot-Arm-1200x565.jpg)


#  **Pick and place bot**


### What is a pick and place robot?
* Pick and place robots are commonly used in modern manufacturing environments. 
* Pick and place automation speeds up the process of picking up parts or items and placing them in other locations.
* Automating this process helps to increase production rates. 
* Pick and place robots handle repetitive tasks while freeing up human workers to focus on more complex work.

![](https://4.imimg.com/data4/CA/YF/MY-8445550/pick-and-place-robotic-arm-500x500.jpg)


## **How pick and place robots work?**


Typically mounted on a stable stand, pick and place robots are positioned to reach different areas to perform work. They use advanced vision systems to identify, grasp and move objects from one place to another. With a variety of design options available, pick and place robots can be configured with various end-of-arm tooling options for use in different applications, such as assembly, packaging or bin picking. For example, pick and place robots may be used to pick up items for an order and place them in a box for packaging, or they may be used to pick up parts needed for assembly and move them to the next location.

## **Benefits of pick and place robots**


* The primary benefits of pick and place robots are speed and consistency. 
* Robots can be customized to meet specific production requirements, and they’re easily programmable so they can be used for multiple applications. 
* While designs vary, pick and place robots are often small in size and lightweight, making them ideal for use in applications where space is        
 limited.
* Pick and place robots help to increase output, aiding with the picking and packaging processes in warehouse settings. 
* They are flexible and have the appropriate design.


One of the most common type of pick and place robots is the **Robotic arm.** 
## **ROBOTIC ARM**
1. A 5-axis robotic arm robot can be used for standard pick and place applications where objects are picked up and moved to other locations in a single plane. A 6-axis robotic arm robot is used for more complex applications, such as when objects must be twisted or re-oriented before being placed in another location.
2. As we continue to automate the world to make our lives easier, the fundamental nature of work is changing. Manpower required in factories have reduced significantly because most of the work is now being done by machines.
3.  In simple words human arms are being replaced by robotic arms. Consequently, robotic arm takes on the burden of manual, repetitive tasks, freeing people to achieve their potential. 
4. Also these automated arms produce better results, reduces injury and drives industry further. Most importantly using them has also helped in making processes more efficient and less noisy.
 Availability of robotic arms for monotonous and dangerous tasks has reserved human hands for critical and safer work, resulting in elevation of their value.
 This article aims to provide you with working of it, parts comprising it, its applications and projects related to this incredible technology.
### **PICK N PLACE ROBOT**

![](https://tse3.mm.bing.net/th?id=OIP.pIG6gAX1a4SBOEU1cS5HggHaHa&pid=Api&P=0&w=300&h=300)

Let us see what the pick and place robot actually consists of:


•	**A Rover**: It is the main body of the robot consisting of several rigid bodies like a cylinder or a sphere, joints and links. It is also known as a manipulator.

•	**End Effector**: It is the body connected to the last joint of the rover which is used for the purpose of gripping or handling objects. It can be an analogy to the arm of a human being.

•	**Actuators**: They are the drivers of the robot. It actually actuates the robot. It can be any motor like servo motor, stepper motor or pneumatic or hydraulic cylinders.

•	**Sensors**: They are used to sense the internal as well as the external state to make sure the robot functions smoothly as a whole. Sensors involve touch sensors, IR sensor etc.

•	**Controller**: It is used to control the actuators based on the sensor feedback and thus control the motion of each and every joint and eventually the movement of the end effector.
>>_**COMPONENTS AND RESOURCES USED**_

|Sl No|Electrical components|Mechanical component|Mechanism/working Principle Identified|Links|
|-----|---------------------|--------------------|--------------------------------------|-----|
|1.PICK AND PLACE MULTI-AXIS Robotic ARM|Sensor, motor drive, AC servo motor|Gripper|Sophisticated sensor mechanism|https://microcontrollerslab.com/pick-place-multi-axis-robotic-arm-arduino/|
|2.DIY Arduino Robot Arm with Smartphone Control|3D printer, DC supply, Oscilloscope, Microcontroller board|shaft|Gripper mechanism is used for the collection of items|https://howtomechatronics.com/tutorials/arduino/diy-arduino-robot-arm-with-smartphone-control/|
|3.Automatic Pneumatic Pick And Place Machine, 10-15 kW|Head Vacuum Detection system to detect components|Spring Loaded pick up nozzle|Automatic controlled|www.indiamart.com/proddetail/pneumatic-pick-and-place-machine-13901645455.html|
4.Basic pick N place robot|Easy-to-assemble wooden base, 9V battery snap, USB cable,Breadboard pins|End effector,Rover base|The basic function of a pick and place robot is done by its joints|https://www.elprocus.com/pick-n-place-robot/|

## Working of a Basic Pick N Place Robot:
The basic function of a pick and place robot is done by its joints. Joints are analogous to human joints and are used to join the two consecutive rigid bodies in the robot. They can be rotary joint or linear joint. To add a joint to any link of a robot, we need to know about the degrees of freedom and degrees of movement for that body part. Degrees of freedom implement the linear and rotational movement of the body and Degrees of movement imply the number of axis the body can move.
 A Simple Pick N Place Robot
A simple pick and place robot consists of two rigid bodies on a moving base, connected together with rotary joint. A rotary joint is a one which provides rotation in 360 degrees around any one of the axes.

![](https://www.elprocus.com/wp-content/uploads/2013/09/A-Simple-Pick-and-Place-Robot.jpg)

•	The bottom or the base is attached with wheels which provide linear movement.

•	The 1st rigid body is fixed and supports the second rigid body to which the end effector is provided.

•	The 2nd rigid body is provided with movement in all 3 axes and has 3 degrees of freedom. It is connected to the 1st body with a rotational joint.

•	The end effector should accommodate all 6 degrees of freedom, in order to reach all sides of the component, to take up position to any height.

On a whole, the basic pick and place robot works as follows:


•	The wheels underneath the base help to move the robot to the desired location.

•	The rigid body supporting the end effector bends or straightens up to reach the position where the object is placed.

•	The end effector picks up the object with a strong grip and places it at the desired position.

Now that we have got a brief idea of the pick and place robot, the basic question is how it is actually controlled.
* A simple pick and place robot can be controlled by controlling the movement of its end effector. The motion can be using hydraulic motion, i.e. using hydraulic fluid under pressure to the drive the robot, or using pneumatic motion, i.e. using pressurized air to cause mechanical motion. However the most effective way is using motors to provide the required motion. The motors have to be controlled in order to provide required motion to the robot and the end effector.
Working Example of Controlling a Pick N Place Robot
* How about controlling the robot with a just a few buttons on the keypad? Yes, it is possible! Just pressing the required button, we can transmit command to the robot to make it move in any direction to achieve our task. Moreover this can be achieved using simple wireless communication.
### Let’s see how this actually works:
* The transmitter part consists of the keypad interfaced to the microcontroller. Any button number in decimal format is converted to 4 digit binary by the microcontroller and the parallel output at one of its port is applied to the encoder. The encoder converts this parallel data to serial data and this is fed to the transmitter, fitted with an antenna to transmit the serial data.
* The receiver side consists of a decoder interfaced to the microcontroller. The decoder converts the received command in serial format to the parallel form and gives this data to the microcontroller. Based on this command the microcontroller sends the appropriate input signals to the motor drivers to drive the respective motors.
 The system consists of two motors for providing motion to the whole robot and two other motors to provide the arm motion. The end effector or the gripper needs to be controlled to apply proper pressure on the object to handle it effectly, to give it a soft grip. This is ensured by controlling the arm motors through proper command. The output from the arm motors is connected to a 10Ohms/2W resistor and at the time of motor over load or locked condition, a high voltage is developed across the resistor, which causes a logic high level at the output of the optoisolator and the interrupt pin of the microcontroller connected to the optoisolator output through a pnp transistor gets logic low signal, which halts all other operations of the gripper.
Thus through simple RF communication, we can actually control a pick and place robot.




 
## **Practical Applications of Pick and Place Robot:**


* **Defense Applications**: It can be used for surveillance and also to pick up harmful objects like bombs and diffuse them safely.
* **Industrial Applications**: These robots are used in manufacturing, to pick up the required parts and place it in correct position to complete the machinery fixture. It can be also used to place objects on the conveyer belt as well as pick up defective products from the conveyer belt.
* **Medical Applications**: These robots can be used in various surgical operations like in joint replacement operations, orthopedic and internal surgery operations. It performs the operations with more precision and accuracy.


_Pick and place robotic arm is a system which can be designed in many different ways according to its applications. Further they heavily depend on joints, which are used to join the two consecutive rigid bodies in the robot and can be rotary joint or linear joint. Joints principally define the movement of the arm as they decide the degree of freedom of the components. Consequently, all robotic arm consists of following basic components._


![](https://tse4.mm.bing.net/th?id=OIP.LACjwz-yn5qwr3R7cLLmVwHaEr&pid=Api&P=0&w=250&h=158)


### Credit Sources:
### 1. https://6river.com/what-is-a-pick-and-place-robot/
### 2.https://www.elprocus.com/pick-n-place-robot/#:~:text=A%20simple%20pick%20and%20place,wheels%20which%20provide%20linear%20movement.
### 3. https://engineering.eckovation.com/pick-place-robotic-arm/
### 4. YouTube.
### 5.https://youtu.be/1C_9PN-yDVg
### 6.https://youtu.be/AbtSegbV0tw



