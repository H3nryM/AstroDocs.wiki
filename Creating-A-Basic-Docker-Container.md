<h2 align="center">Objective: To document the basics of Docker containers.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Overview](#overview)
- [Writing a Dockerfile](#writing-a-dockerfile)
- [Building an image](#building-an-image)
- [Running a container](#running-a-container)
- [Troubleshooting](#troubleshooting)

# Prerequisites
To understand the content on this page, you should know
- Basic Linux (`cd`, `ls`, etc. (no pun intended))
- Basic ROS2 commands (`ros2 topic list`, `ros2 run <args>`, 'colcon build`, etc.)
- The content of our [[Software Setup]] page, **especially the [Why containers](https://github.com/VTAstrobotics/Documentation/wiki/Software-Setup#why-containers) section**

# Overview
Our goal is simple: use ROS2 on a Jetson Nano to move a motor with a controller. Thus, this document should give you the necessary tools for understanding—and using—containerization on this team.

That being said, I intend to explain [[Developer Containers]] on a separate page.

# Writing a Dockerfile
A Dockerfile is just a description of your container. With a virtual machine, you may have the Ubuntu 22.04 disk image installed on your machine running in VMWare with some custom settings. Dockerfiles is how you can do the same for containers, but you have significantly more freedom.

# Building an image


# Running a container


# Troubleshooting

