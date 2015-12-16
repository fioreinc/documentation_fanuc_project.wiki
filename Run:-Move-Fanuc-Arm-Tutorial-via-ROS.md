1. Put robot in AUTO mode
2. Turn Teach Pendant off
3. Select the 'ROS' program by pressing "Select" => Find "ROS" => hit "ENTER"
4. Press the cycle start button on the control cabinet
5. Don't do anything else with the controller
6. On computer, run roscore in one terminal instance
7. On computer, run 
[code]
roslaunch fanuc_lrmate200ib3l_moveit_config moveit_planning_execution.launch sim:=false robot_ip:=192.128.100.150
[/code]
8. This opens up moveit.rviz, a graphical program

To use moveit.rviz:
1. Under "Motion Planning", click the Context tab
2. Under Kinematics, make sure "Allow Approximate IK Solutions" is checked, and "Use Collision-Aware IK" is unchecked
3. Click "Planning" tab.
4. Under "Query", select the start and goal states by dragging the visualization of the Fanuc
5. Click "Plan" and verify that the path the program chose is reasonable
6. Click "Execute" to make the Fanuc move in real life