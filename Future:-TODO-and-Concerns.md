# Intro

Projects will always have future concerns that can't be addressed right now for one reason or another. It is a good practice to list them out. This wiki page is meant just for that. 

## Concerns

### MOSFET 

By following [this tutorial](http://bildr.org/2012/03/rfp30n06le-arduino/) I was able to get the MOSFET to behave as a switch. [Our MOSFET](http://cdn.sparkfun.com/datasheets/Components/General/FQP30N06L.pdf) is supposed to have fast switching. With that the PWM signal from the Arduino should be creating the same PWM on the output of the circuit. Thus capable of states other than on or off. We made need a MOSFET driver.  

### Grip measurement system

There should be a method for data acquisition of the force at which our gripper grips. This is for a couple of reasons: 
* For the creation of a controller of any type of gripper that we have as an end effector on our system. In order to design a controller using control theory we need the input to the system and the output. In this case, the output is the force that our gripper grips with. In order to accurately measure this we need a grip measurement system capable of accurately measuring the grip strength.
* Our force sensors in the finger tips are known to drift, have hysteresis, and need calibration. In order to achieve this we need an accurate ground truth and ideally an automated method to create calibration parameters for each sensor. This would be useful so that the procedure can be easily repeated. A repeatable procedure is a procedure that will be used. 

One method to create an accurate grip measurement would be to utilize a load cell such as   
[this.](https://www.sparkfun.com/products/13329) We would then need to design a fixture such as the one that can be seen [here.](https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide#load-cell-set-up) Tutorials exist online [(here)](https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide#arduino-code) that demonstrate how to hook up such a system to an Arduino. The Arduino can then interface to ROS using [rosserial_arduino.](http://wiki.ros.org/rosserial_arduino)

## TODO

### Github account

Fioreinc is currently setup as a user account however it should be setup as an organization account. Instructions on how to do that can be found [here.](https://help.github.com/articles/converting-a-user-into-an-organization/) The reason this has not been done is because a separate user account has to be an owner of the organization account. So this should be done when there will always be a Fiore developer that can be an owner of the fioreinc organization account. [here.](https://help.github.com/articles/converting-a-user-into-an-organization/) The reason this has not been done is because a separate user account has to be an owner of the organization account. So this should be done when there will always be a Fiore developer that can be an owner of the fioreinc organization account. 

### Robotic Hand

#### Control
Fiore currently has a functioning hand that can have preset grip capabilities. The goal from this point on would be to integrate touch-response while gripping. This can be accomplished by adding code to the files in motor_code: fiore-intern/Home/arduino-sketches/motor_code where the system will stop after sensing a certain force value through the FlexiForce Sensors.

#### Simulation

Fiore has Gazebo Robot Simulator installed onto the Ubuntu SSD, which can be used to simulate control environments for the robotic arm in combination with a robotic hand. This saves time and money for the company and yourself. We currently have the robotic arm without a hand simulated, not linked, not limited. 
To see this example, open terminal and enter `gazebo`, give the simulator time to start up and navigate to the insert tab, select the `robo_arm_without_hand`, then click anywhere in the simulator to generate the model.

A possible solution if you want to start from scratch may be found here:
http://wiki.ros.org/Industrial/Tutorials/Create%20a%20URDF%20for%20an%20Industrial%20Robot

The 3D CAD files are located here: P:\EMPLOYEES\INTERNS\D - Intelligent Prosthetics Program\SolidWorks\Robot arm
You can find robo_arm_without_hand or robo_arm_with_hand

Or utilizing our current 3D CAD model of the robotic arm with/without the hand can be found here:
http://wiki.ros.org/sw_urdf_exporter

The most recent SW2URDF exporter can be downloaded here: https://groups.google.com/forum/?fromgroups#!topic/ros-sig-solidworks/vmFqDTTHfXE

in conjunction with Fanuc: Hardware notes
