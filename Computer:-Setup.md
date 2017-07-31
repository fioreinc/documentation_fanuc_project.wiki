# Ubuntu

There is a black HP envy tower sitting near the robot. It has a 2 SSDs. One of the SSDs has Windows and the other has Ubuntu 14.04 (Trusty Tahr). 

**NOTE** In order to start the box in Ubuntu you must hold F12 for about 10 seconds right after hitting the power. 

# ROS

## Version
As of July 2015 ROS Indigo is installed on the box. Check here for a list of [ROS distributions.](http://wiki.ros.org/Distributions) We followed the instructions [found here](http://wiki.ros.org/indigo/Installation/Ubuntu) for the install.

## Packages

### Intro

It is important to keep track of all the ROS packages and components that are installed and how they were installed. This wiki page is for that purpose.

Check out your ~/.zshrc/ To see what ROS setup files are being sourced.

### Catkin Tools

Developers [got frustrated](http://www.ros.org/news/2015/03/new-toolchain-for-building-catkin-packages-catkin-tools.html) while working with catkin (the build tool of ROS) and so they created [catkin tools](https://github.com/catkin/catkin_tools). The documentation can be found [here.](http://catkin-tools.readthedocs.org/en/latest/index.html) Catkin tools were installed on our box using `apt-get`.

### Packages installed in our catkin workspace

The following packages are not installed in the default location of `/opt/ros/indigo/' but in our catkin workspace located at `/home/fiore_intern/ros/catkin_workspace/`

#### ros_industrial 

The ROS Fanuc package installation instructions can be [found here.](http://wiki.ros.org/fanuc_experimental)

#### rosserial 

The rosserial package installation instructions can be [found here.](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup)

#### fiore_gripper

This package is our custom code for the gripper. The repository can be found [here.](https://github.com/fioreinc/fiore_gripper)

## Command line and Vim

The command line and vim are setup with my own custom configuration files that can be found in `~/HomeConfig/`. If you wish to remove these configurations you can remove the HomeConfig folder and then change your `~/.zshrc`


