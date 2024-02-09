<h2 align="center">Objective: To document the basics of Docker containers.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Overview](#overview)
- [Writing a Dockerfile](#writing-a-dockerfile)
  - [Base image](#base-image)
    - [Tags](#tags)
  - [Basic image setup](#basic-image-setup)
  - [Adding our files](#adding-our-files)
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
A Dockerfile is just a description of your *image*. With a virtual machine, you may have the Ubuntu 22.04 disk image installed on your machine running in VMWare with some custom settings. Dockerfiles is how you can do the same for containers, but you have significantly more freedom.

## Base image
If you wanted to write your own OS for your container, you could. Or, you can build off an existing one, such as Ubuntu 22.04 with the handy `FROM ubuntu` line. This is pulling a prebuilt Docker image of Ubuntu from DockerHub (GitHub for Docker images).

As you can discover if you Google "ROS docker image," ROS has [their own official docker images on DockerHub](https://hub.docker.com/_/ros/) as well! Therefore, we can begin with the line `FROM ros`.

With Ubuntu, we assumed that `FROM ubuntu` would just pull the newest Ubuntu image (or, maybe we are confused and that's ok too). With ROS, it begs the question a little bit harder: which distro exactly are we pulling? How can we specify which one to use?

### Tags
Tags specify which exact image we are pulling. Ubuntu does not only develop its newest OS! They may have 18.04, 20.04, 22.04, etc. all in development concurrently. Similarly, the ROS team may be supporting several different distributions. Furthermore, the ROS team supports different levels within their distributions such as `core`, `base`, and `desktop`.

To choose which 'variant' we want, Docker uses `tags`. Tags follow a colon in the image name. For example `ubuntu:jammy` would refer to Ubuntu 22.04. When no tag is specified, the `latest` tag is used by default. Thus, it is fairly dangerous to base your image on an image without specifying a tag.

For the purposes of this tutorial, we'll use ROS's `humble-ros-base-jammy` tag, which (hopefully clearly) defines an image to have ROS's `base` package running on Ubuntu 22.04 (Jammy Jellyfish).

Thus, the first line of your Dockerfile should be
```Dockerfile
FROM ros:humble-ros-base-jammy
```

## Basic image setup
At this point, you could use ros2 commands, but they'd be a bit dull as you have nothing to run them on! Still, before you jump in and start playing around, we have a few more basic setup things to do. First, we'd like to run the `apt-get update` command to ensure that all our packages are refreshed on each build. To run any terminal command, you may simply use the `RUN` keyword in your Dockerfile like:
```Dockerfile
RUN apt-get update
```
But hold on! You've forgotten `sudo`! You can't run `apt` commands unless you have superuser privileges. While that is true, by default in our Dockerfile we are root, so we actually can omit `sudo`. This may cause various processes to throw warnings informing you that running things as root is dangerous. If you want, you can switch to a user that you create. We do this in our [developer container's Dockerfile](https://github.com/VTAstrobotics/PHOENIX/blob/c44ce2cc26bed34f80fcf271c5303e5d52fe3273/.devcontainer/Dockerfile#L3-L15) if you'd like an example.

For Python files in ROS2, we need to install an older version of Python's `setuptools`. One day this may no longer be needed. In the meantime, use `pip3` to install `setuptools==58.2.0`.

But we don't have `pip`, so install `pip` *before* `setuptools`. You know how to do that, but this one is a tiny bit tricky because it comes up with a few prompts. Thus, you'll need the `-y` and `--no-install-recommends` flags.

Your Dockerfile should now look like
```Dockerfile
FROM ros:humble-ros-base-jammy

RUN apt-get update
RUN apt-get install -y --no-install-recommends

RUN pip3 install setuptools==58.2.0
```

## Adding our files
This one's easy! I can add our files! Just `RUN git clone ...`! Well, yes, but also no. You *could*, but you'd also need to put your GH credentials in your Dockerfile. That's extremely insecure. You could mitigate this issue in a number of ways, perhaps by creating a dummy account, but you can't get around the fact that you are downloading your entire codebase each time you build your image. What a waste.

Instead, what if you just clone the repository on your host machine? Then you'd only need to clone it once, right? Then you could copy the files into your container—no credentials required! Well, besides the credentials stored locally on the host machine. But no public Dockerfile has them. Docker has a handy command for just this: `COPY`. It works just like the `cp` bash command. So, we might put `COPY folder_name1/ ./folder_name2/`.

This looks for `folder_name1` in the directory containing your Dockerfile and copies it to the current directory in your container. Since you haven't changed your container's directory yet, this would place the folder within your `root` directory and name it `folder_name2`.

That's nice for static files, but what if you are modifying them? For example, let's say you are in your container and you realize that a variable `x` in your code needs to be negated. With this setup, you'd have to shut down your container, open the file, negate `x`, and rebuild the container before you could test it again. Or, you could make your modifications in the container, but it would only exist within that container and not persist across images. 

Both choices are bad.

Instead, we can volume mount this directory. Instead of making an entire copy, volume mounting simply accesses the files where they exist on the host file system. You can now edit these files directly within your container.

This is not done within your Dockerfile, so we actually don't need to change anything here! See [Running a container](#running-a-container) for details on mounting.

# Building an image


# Running a container


# Troubleshooting

