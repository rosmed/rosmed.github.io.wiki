Installing ROS packages
========================
(You may skip this step, if you set up the ROS environment using the Docker image provided in this tutorial.)

We will copy two ROS packages into the katkin workspace:

~~~~
$ cd /root/catkin_ws/src
$ git clone https://github.com/rosmed/ismr19_description
$ git clone https://github.com/rosmed/ismr19_moveit
~~~~
Additionally, we also copy a ROS node that streams the transformations of the robot link to 3D Slicer via ROS-IGTL-Bridge. 
~~~~
$ cd /root/catkin_ws/src
$ git clone https://github.com/tokjun/ros_bx_robot_bridge
~~~~
Then, run catkin_make
~~~~
$ cd ..
$ catkin_make
$ source devel/setup.bash
~~~~

Launching the ROS packages
==========================
!! The following steps will be revised -- not sure if we will use demo.launch !!

We launch the universal robot with a custom needle hodler on rviz using the following command:
~~~~
$ roslunch ismr19_moveit demo.launch
~~~~





