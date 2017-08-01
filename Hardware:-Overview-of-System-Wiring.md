## Diagram of Entire System

### Overview of Communication Channels

This diagram gives a conceptual overview that explains how all the different components communicate. You can think of the Arduino as a middleman that facilitates communication between the Dextrus Hand and the PC. This makes it so we don't have to deal with the challenge of dragging lots of wires all the way from the hand (along the Fanuc) to the PC. Rather, we can connect them to the Arduino which is located next to the hand. The Arduino communicates to the PC wirelessly via the Xbee.

![](https://docs.google.com/drawings/d/1xs14WGbnCxka2u94CBPFDEfXFoOe2WqEKHU7_EGWHf4/pub?w=1440&h=1080)

This explains how the components of the system are connected to the Arduino which then communicates with the PC. The system was designed to be easy to disassemble and then work on individual components. 

![](https://docs.google.com/drawings/d/1ldNGXI3eF4SNvDg-ptdTFdPHmCl9WWkrpmJtWNOusAs/pub?w=1051&h=1921)

### Connector 25 pin 

We created a 25 pin connector to separate the components of the system from the hardware that communicates with the computer. This was done for a couple of reasons: 

First, code exists to talk to the components using both LabView and ROS. The Labview code is on the windows HD partition that and the ROS code is on the Ubuntu partition. Currently, this documentation is being written with only the ROS code in mind. However, in theory, the male DB25 can connect to the female DB25 which connects the NiDaq hardware that sits on joint one of the robot. Labview then talks to the NiDaq hardware. 

Second, this makes disconnecting and working on the components separately easier. 

![](https://github.com/fioreinc/documentation_fanuc_project/blob/master/images/connector_25_pin.png)

### Connector 4 Pin 

A 4 pin connector was created so that the components that sit on the side of the robotic arm can be disconnected and worked on separately.

![](https://github.com/fioreinc/documentation_fanuc_project/blob/master/images/connector_4_pin.png)

### Connector 12 Pin 90 Degree

A 12 pin 90 degree connector was purchased so that the Arduino could be powered by the 12 pin connection on the side of the robotic arm.

![](https://github.com/fioreinc/documentation_fanuc_project/blob/master/images/connector_12_pin_90_degree.png)

The 12 pin on the side of the robotic arm provides 24v we had to step that down to 12v for the Arduino. So there is a gray plastic box on the side of the robotic arm containing a voltage divider to do this. A diagram of the circuit is provided below:

![](https://github.com/fioreinc/documentation_fanuc_project/blob/master/images/diagram_voltage_divider.png)
