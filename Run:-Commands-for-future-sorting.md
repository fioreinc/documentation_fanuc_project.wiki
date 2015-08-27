## Intro 

ROS is primarily a command line environment. That means we run terminal commands to launch code that we have written. This results in a lot of "one-liner" that are good to hold on to. Ideally, they would be placed in a wiki page that functions as a tutorial. This page is meant so that we can save all the "one-liners" even the ones that have not made it to a tutorial wiki page.  

Comes from our  fiore_gripper repository. Launches a simple python file that publishes to the topic `/gripper_input`.

    $ rosrun demo_gripper_control talker.py

Starts communication with the xbee that is on top of on the Arduino. Publishes and subscribes to any topics that are in the Arduino sketch that is running. 

    $ rosrun rosserial_xbee xbee_network.py /dev/ttyUSB0 1

Needs the `ros_state` pc program to be running on the robot controller. Launches rviz and simply shows the current state (position) of the robot.

    $ roslaunch fanuc_lrmate200ib_support robot_state_visualize_lrmate200ib3l.launch robot_ip:=192.128.100.150

Needs the `ros` tp program to be running on the controller. Launches rviz and allows you to move the robot using rviz as a gui.

    $ roslaunch fanuc_lrmate200ib3l_moveit_config moveit_planning_execution.launch sim:=false robot_ip:=192.128.100.150

    