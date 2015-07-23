## Overview

We have the LR Mate 200iB 3L manufactured in 2003. Our software version is HandlingTool M6.11-1A. This version number is important to know. Our version is dated. They are now on version M7 which our system isn't even capable of updating to. 

We used [this blog post](http://www.mrplc.com/kb/First-Experience-Fanuc-LR-Mate-200iB-Robot_29.html) as a good overview of our system. It is the experience of a guy setting up the same model of robot for his manufacturing application. 

## Joint Limits

The joint limits are specified in the pdf fanuc_joint_specs.pdf. You can find it in the [docs folder](https://github.com/fioreinc/documentation_fanuc_project/tree/master/docs).

## End Effector Connector

I always have a difficult time knowing what to call this connector. Basically, this is a 12 pin connector on the side of the arm near joint 5. This is meant to have some digital inputs and outputs that can be controlled through Karel. This is useful when you have sensors and actuators. There is a diagram of the connector in the [docs folder](https://github.com/fioreinc/documentation_fanuc_project/tree/master/docs) as "fanuc_signal_interface_connector.pdf"