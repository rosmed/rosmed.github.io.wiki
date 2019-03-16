Setting Up ROS Environment for Tutorial
========================================

Prerequisite
------------
In this tutorial, we will use ROS Kinetic, which supports Wily (Ubuntu 15.10), Xenial (Ubuntu 16.04) and Jessie (Debian 8) for Debian. See [Installation page](http://wiki.ros.org/kinetic/Installation/Ubuntu) for detail.

Native Linux Machine
-----------------------
Please follow [Installation page](http://wiki.ros.org/kinetic/Installation/Ubuntu).

On Docker
---------
[Docker](https://www.docker.com/) must be installed prior to the installation. To install the Docker image for the tutorial, open the terminal and run the following command:

~~~~
$ docker pull docker pull rosmed/docker-ros-igtl
$ docker run -it --rm -p 6080:80 -p 28944:18944 rosmed/docker-ros-igtl
~~~~

In this example, the HTTP port (port 80) and the OpenIGTLink port (port 18944) on the docker container are mapped to ports 6080 and 28944 on the host computer respectively. The '--rm' option will remove the container upon termination.



