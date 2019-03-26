Installing ROS packages
========================
(You may skip this step, if you set up the ROS environment using the Docker image provided in this tutorial.)

On the ROS computer, we open a terminal and copy two ROS packages into the katkin workspace:
~~~~
$ cd /root/catkin_ws/src
$ git clone https://github.com/rosmed/ismr19_description
$ git clone https://github.com/rosmed/ismr19_moveit
~~~~
Additionally, we also copy IGTL Exporter, which streams the transformations of the robot link to 3D Slicer via ROS-IGTL-Bridge. 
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

Launching IGTL Exporter
=======================
To launch the IGTL Exporter, open another terminal and run the following command:
~~~~
$ cd catkin_ws
$ source devel/setup.bash
$ rosrun bx_robot_bridge igtl_exporter.py
~~~~

Loading Patient Model
=====================
We will load the surface model of the patient. First, we download the model:
~~~~
$ cd ~
$ mkdir models
$ cd models
$ wget -O ismr19.scene https://bit.ly/2OpSdKM
~~~~

From rviz, open the "Scene Objects" tab in the "MotionPlanning" frame, click the "Import File" button in the "Current Scene Objects" section, choose the downloaded file ("Skull.stl") in the "Import Object" dialog box, and click the "Open" button. The model of the skull appears on the 3D viewer. 

Now you can move and rotate the skull model by dragging the arrows and disks shown around the skull model. Once the skull is placed at the desired location/orientation, click the "Context" tab in the "MotionPlanning" frame.














