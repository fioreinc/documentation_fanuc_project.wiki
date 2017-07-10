## Overview 

The Robotic Operating System (ROS) is a framework for collaborative robotics software development. It has been around for more than five years and has seen a growing support from then open source community, including individuals and companies. A short blurb about the main idea along with great video can be found [here.](http://www.ros.org/about-ros/)

ROS was born out of a growing problem in the robotics community. As new algorithms were being developed, it became increasingly difficult to repeat results. Robotics is inherently challenging because it involves both hardware and software configuration. Also, researchers may choose to implement their algorithms in different languages. In order to deal with the varied landscape of robotics development, it became clear that a unified way to deploy applications was necessary. Not only that, the deployment method must allow different components of the application to be written in different languages and be able to talk with each other. 

More details of the [core components of ROS.](http://www.ros.org/core-components/) This is a great place to start in order to get your bearings on the capabilities of ROS. 

### What ROS means in implementation

ROS was developed to work in Ubuntu. Other platforms are coming, but they are not completely supported as of yet. 

Basically, your robotics system (or any robotics system) can be broken down into separate processes. Usually, C drivers that talk to the hardware and then either C++ or Python code that implement the higher level algorithms such as image processing or inverse kinematics solutions for a robotic arm. 

In ROS world  these processes are called nodes and they are orchestrated by ROS. (this means they are configured, started, and controlled by a ROS command run in the terminal) ROS then allows these nodes to communicate to each other via topics. Each node can either publish or subscribe to a topic.

### How code is organized 

ROS [describes it](http://wiki.ros.org/catkin/conceptual_overview) best, "A build system is responsible for generating 'targets' from raw source code that can be used by an end user. These targets may be in the form of libraries, executable programs, generated scripts, exported interfaces (e.g. C++ header files) or anything else that is not static code. In ROS terminology, source code is organized into ["packages"](http://wiki.ros.org/Packages) where each package typically consists of one or more targets when built."

There is a particular way to lay out your folder structure for a package you are working on. More information on that can be [found here.](http://wiki.ros.org/catkin/workspaces) 

## Where to go next

In order to really understand ROS you must work with it. Luckily, ROS has created [a great set of well-documented tutorials.](http://wiki.ros.org/ROS/Tutorials). Start there. It would also be good to start familiarizing yourself with Arduino and using it for controls, as you will soon learn this will be a node in your ROS program along with any other hardware components. I have found that working with the components(Arduino,XBee,Fanuc) and building up to ROS has served best.

**Note:** You do not need to do the first tutorial "Installing and Configuring Your ROS Environment" because ROS is already installed, but read through it.  

**Note:** It will take at least a couple days to go through the tutorials. It is well worth it and necessary for working with this project. 

# ROS Cheat Sheet

[pdf source](https://github.com/ros/cheatsheet/releases)
