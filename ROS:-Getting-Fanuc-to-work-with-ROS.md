## Overview

ROS contains a group of packages that are grouped under the name [ROS Industrial.](http://wiki.ros.org/Industrial) The goal of all of these packages is to allow ROS to work well with industrial robots. It is quite exciting. Companies have created [a Consortium](http://rosindustrial.org/ric-americas/) to continue supporting development of the code. You know they're serious because they have to make a financial commitment. [This YouTube video](https://www.youtube.com/watch?v=GoAS9bmlenA&feature=youtu.be) give a good broad overview of ROS Industrial. 

### Fanuc System Changes

In order so that programs can be run in "Auto" mode. I had to change "Remote/Local setup" so that programs can be started by pressing the "Cycle Start" button on the controller. This was done by MENUS -> SYSTEM -> Config -> "36. Remote/Local setup" I changed the value from "Remote" to "Local"  

I removed all passwords from the controller following the instructions on [this post.](http://www.robot-forum.com/robotforum/fanuc-robot-forum/were-to-find-reset-password-options/)

### ROS and Fanuc

[Google forum thread where I got direct help from the guy that wrote the ROS fanuc code.](https://groups.google.com/forum/#!topic/swri-ros-pkg-dev/G3otem2qXFY)

