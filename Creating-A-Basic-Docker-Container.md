<h2 align="center">Objective: To document the basics of Docker containers.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Overview](#overview)
- [Writing a Dockerfile](#writing-a-dockerfile)
  - [Base image](#base-image)
    - [Tags](#tags)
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

## Base image
If you wanted to write your own OS for your container, you could. Or, you can build off an existing one, such as Ubuntu 22.04 with the handy `FROM ubuntu` line. This is pulling a prebuilt Docker image of Ubuntu from DockerHub (GitHub for Docker images).

As you can discover if you Google "ROS docker image," ROS has [their own official docker images on DockerHub](https://hub.docker.com/_/ros/) as well! Therefore, we can begin with the line `FROM ros`.

With Ubuntu, we assumed that `FROM ubuntu` would just pull the newest Ubuntu image (or, maybe we are confused and that's ok too). With ROS, it begs the question a little bit harder: which distro exactly are we pulling? How can we specify which one to use?

### Tags
Tags specify which exact image we are pulling. Ubuntu does not only develop its newest OS! They may have 18.04, 20.04, 22.04, etc. all in development concurrently. Similarly, the ROS team may be supporting several different distributions. Furthermore, the ROS team supports different levels within their distributions such as `core`, `base`, and `desktop`.

To choose which 'variant' we want, Docker uses `tags`. Tags follow a colon in the image name. For example `ubuntu:jammy` would refer to Ubuntu 22.04. When no tag is specified, the `latest` tag is used by default. Thus, it is fairly dangerous to base your image on an image without specifying a tag.

For the purposes of this tutorial, we'll use the `humble-ros-base-jammy` tag, which (hopefully clearly) defines an image to have the base layer of ros running on Ubuntu 22.04 (Jammy Jellyfish).

# Building an image


# Running a container


# Troubleshooting

