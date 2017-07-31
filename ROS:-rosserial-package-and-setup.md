## Overview

[ROSserial](http://wiki.ros.org/rosserial) is a package for wrapping ROS messages in a standardized form in order to be sent over serial. 

This [overview](http://wiki.ros.org/rosserial/Overview) gives implementation details of the library.

As part of the package there are several client libraries. We are interested in the [rosserial_arduino](http://wiki.ros.org/rosserial_arduino) library and the [rosserial_xbee](http://wiki.ros.org/rosserial_xbee) library. (Written 7/24/15)

## Installation 

[This rosserial_arduino tutorial](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup) covers installation of the rosserial library. When "Installing Binaries on the ROS workstation" you must also run `sudo apt-get install ros-indigo-rosserial-xbee`.

Right now we went with "Installing from Source onto the ROS workstation" because of [this issue](https://github.com/ros-drivers/rosserial/issues/179). I fixed the issue with [this pull request](https://github.com/ros-drivers/rosserial/pull/190#issuecomment-124297660) but it will be awhile until the change is seen by the public binaries i.e. `sudo apt-get` will install the version without the issue.

## XBee

### Python files

Rosserial_xbee has two important files. setup_xbee.py and xbee_network.py. So important in fact that a description can be found on the [first page](http://wiki.ros.org/rosserial_xbee) of the rosserial_xbee ROS wiki. 

### Network Setup (setup_xbee.py)
Rosserial_xbee has [one good tutorial.](http://wiki.ros.org/rosserial_xbee/Tutorials/Example%20Network) Information below came from following that tutorial. 

Rosserial has a script for setting up the XBee called setup_xbee.py. This script only changes some of the configuration. So if you use it, you may need to reset your xbee configuration to default before. Instructions on how to do that can be found [here.](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu/all#troubleshooting)

Run the following to get more info on the script:

    rosrun rosserial_xbee setup_xbee.py --help

The script won't work until you change the baud rate in XCTU. Default on the XBee is 9600. However the script tries to connect with a baud of 57600. So I set the BD to 57600 before running the script. I ran the following script. I set the ID to 6612 so that it is on a unique network. Meaning if another XBee not apart of the system is running near our system, it won't talk with our XBee's. 

    rosrun rosserial_xbee setup_xbee.py -P 6612 -C /dev/ttyUSB0 0

The above was run on the XBee that will be connected to the USB. I then had to take the XBee out of the dongle. Get the XBee that will be on the Arduino. Plug it into the dongle. Configure it as shown below. Then place that XBee back on the Arduino. 

    rosrun rosserial_xbee setup_xbee.py -P 6612 /dev/ttyUSB0 1

Source code of setup_xbee.py can be found [here.](https://github.com/ros-drivers/rosserial/blob/hydro-devel/rosserial_xbee/scripts/setup_xbee.py)
