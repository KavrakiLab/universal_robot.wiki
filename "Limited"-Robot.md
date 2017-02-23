Background: The UR5 has 360 deg rotation on joints 1-3, and 720 on joints 4-6. If you load up the robot urdf with the full range of motion, it has a very very difficult time planning anything that is not very near to it's current configuration. We theorize that this is due to a bad distance metric being used by the planner or dictated by MoveIt. Potentially this is due to the way MoveIt is characterizing the state space of the robot, but more works needs to be done here. 

How it's working now: 
I added in a "limited" parameter into the top level launch files for the robots. This is in both the gazebo launch files "ur_gazebo ur5_blah.launch" and in the "ur_modern_driver ur5_blah.launch". 

What this does is it will load the ur5_blah_robot_limited.xacro (or something similar for the different configurations, with/without gripper) so it will limit the joint angles of joints 4-6 to only 360 degrees. This makes it plan very effectively.

BUT THIS SHOULD JUST BE A STOPGAP UNTIL WE SOLVE THE REAL PROBLEM! 