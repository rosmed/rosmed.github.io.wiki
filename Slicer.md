Installing 3D Slicer and Extensions
===================================

The latest version of 3D Slicer (4.10.1 as of March 2019) is available at [3D Slicer download page](https://download.slicer.org/). Download a binary file for your environment (e.g. Windows, Mac, Linux) and install on the system. 

After launching the software, open the Extension Manager ("View" -> "Extension Manager"), and install the following extensions:

- SlicerOpenIGTLink
- SlicerIGT

After restarting the 3D Slicer, you should see plug-in modules for those extensions under "IGT" section of the modules menu.

Testing Communication with ROS using ROS-IGTL-Bridge
==================================================

First, we launch a roscore from a terminal on the Linux (with ROS):
~~~~
$ roscore
~~~~

Then we launch the ROS-IGTL-Bridge. Open another terminal, and run the following commands:
~~~~
$ cd ~/catkin_ws
$ source devel/setup.bash
$ roslaunch ros_igtl_bridge bridge.launch
..
[ROS-IGTL-Bridge] Please type <1> or <2> to run node as OpenIGTLink client or server
1 : Server
2 : Client
~~~~
The terminal will prompt to choose the type (Server or Client) followed by the host information (the port number for both cases, and IP if the bridge is launched as a server). In this tutorial, we will run the bridge as a server and use port 18944. It is also possible to edit the launch files and set your IP & Port in the file. Run the node as server or client by adjusting the parameter RIB_type. Open the file and uncomment the lines:

~~~~
$ <!--param name="RIB_server_ip" value="111.111.111.111" type="str"/-->
$ <!--param name="RIB_port" value="18944" type="int"/-->
$ <!--param name="RIB_type" value="client" type="str"/-->
~~~~

Once the bridge becomes ready, open 3D Slicer (if has not been opened yet), and open the OpenIGTLinkIF module (Modules menu-> "IGT" -> "OpenIGTLinkIF"). Then create a new node by clicking the "+" button under the "Connectors" list, and configure it from the "Properties" section as follows:
- Name: "IGTLConnector" (default)
- Type: "Client" (default)
- Status: Leave unchecked (default)
- MRMLNodeAlgorithm: Leave unchecked
- Hostname: localhost (if Docker is used) or the IP of the ROS machine (for non-Docker environment)
- Port: 28944 (if Docker is used with "-p 28944:18944" option) or 18944 (default for non-Docker environment

After configuring the connector, click the "Active" checkbox. If the 3D Slicer is successfully connected to ROS-IGTL-Bridge, the status field on the connector list of the OpenIGTLinkIF will show "ON."

Open a new terminal on the Linux (with ROS), and run the following commands:
~~~~
$ cd ~/catkin_ws
$ source devel/setup.bash
$ roslaunch ros_igtl_bridge test.launch  
~~~~
The test node sends a "ROS_IGTL_Test_Transform" with random translation, a random "ROS_IGTL_Test_Point", a random "ROS_IGTL_Test_Pointcloud" including 20 points, a "ROS_IGTL_Test_String" and a "ROS_IGTL_Test_PolyData". You can confirm them from "I/O Configuration" in the OpenIGTLinkIF module. (Make sure to unfold "Scene"->"IGTLConnector1"->"IN").

Those data will show up on 3D Slicer.

After confirming that the bridge is working, disconnect 3D Slicer by unchecking the "Active" checkbox. Once the connection status becomes "OFF" on 3D Slicer, stop the bridge and test nodes by pressing Ctrl-C on the terminals.





