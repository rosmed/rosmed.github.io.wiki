Setting up a universal robot arm on ROS
=======================================

Obtain ROS packages
========================
(You may skip this step, if you set up the ROS environment using the Docker image provided in this tutorial.)

We will copy two ROS packages into the katkin workspace:

~~~~
$ cd /root/catkin_ws/src
$ git clone https://github.com/rosmed/ismr19_description
$ git clone https://github.com/rosmed/ismr19_moveit
~~~~
Additionally, we also copy a ROS node that streams the transformations of the robot link to 3D Slicer via ROS-IGTL-Bridge



and run catkin_make
~~~~
$ cd ..
$ catkin_make
$ source build/setup.bash
~~~~





