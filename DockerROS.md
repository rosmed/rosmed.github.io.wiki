A Docker image for the ISMR Workshop tutorial was set up as follows.

Base Docker Image
-----------------
The base Docker image (vnc-ros-kinetic-full) developed by Christian Henkel was derived from [a Docker Hub repository](https://hub.docker.com/r/ct2034/vnc-ros-kinetic-full/). This Docker image comes with:
- Ubuntu 16.04
- ROS Kinetic
- HTML5 VNC Server

The Docker image was extended to include ROS-Industrial, OpenIGTLink, and ROS-IGTL-Bridge. The Dockerfile is available at [GitHub](https://github.com/rosmed/docker-ros-igtl) and its image is distributed at [Docker Hub](https://cloud.docker.com/u/rosmed/repository/docker/rosmed/docker-ros-igtl).

