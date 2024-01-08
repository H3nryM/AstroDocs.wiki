<h2 align="center">Objective: To help you get an environment to code a robot.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Overview](#overview)
- [How to get a working VM](#how-to-get-a-working-vm)
- [How to install Docker](#how-to-install-docker)
- [How to clone our git repo](#how-to-clone-our-git-repo)
- [How to run it](#how-to-run-it)
- [Why is this so complicated?](#why-is-this-so-complicated)
  - [Why we can't just use Arduino IDE for everything](#why-we-cant-just-use-arduino-ide-for-everything)
  - [Why git](#why-git)
  - [Why Docker](#why-docker)

# Prerequisites
You will need
- A personal computer (preferably a laptop so it is physically portable)
- A bit of space (preferably a decent amount of storage space, like 32GB)
  - You can purchase an external hard drive with 2 TB of space for under $50 nowadays, that's what I did

This is the most basic software documentation. The intent is for anyone to be able to read it, use it, and learn from it. If that is not the case, we've failed. Please reach out to someone for help setting up, and then come back here to improve this page for the next person.

# Overview
We are going to install a virtual machine (VM) onto your computer, which will use an operating system called Ubuntu (a Linux distribution). In that VM, we will install Docker and then clone our git repository. Finally, we will run our Docker container which will get you ready to go.

# How to get a working VM
- Download [VMWare](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) or a virtual machine platform of your choice.
  - This software lets you run other operating systems on top of your current one and tricks them into thinking they're a real computer
- Download the latest LTS (Long Term Service) version of [Ubuntu Desktop](https://ubuntu.com/download/desktop).
  - This is just like downloading Windows or MacOS. You are downloading an entire operating system, which can take a bit of time and space.
- Create a new VM using VMWare and select your operating system disk image (`.iso`)
- Click next until you hit install
  - Default settings are usually fine, but there may be some minor settings you have to change. Luckily, you can always change settings later.
- Once it's done, you should have a fully functioning virtual machine!

# How to install Docker
Navigate to the Ubuntu Docker Engine page [here](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository). The rest of this section is merely supplementary to those instructions.

- Install Docker Engine using `apt`
  - Confirm it works with `sudo docker run hello-world`
  - Relieve yourself of the need to use `sudo` for each docker command with `sudo usermod -aG docker $USER`, followed by a restart
- [Install VSC](https://code.visualstudio.com/)
- Install the dev containers extension in VSC
  - [Helpful screenshot](https://drive.google.com/file/d/1TRckGB3BruRVE5MEdEnuyp_1G04xIk_R/view?usp=drive_link)

> Note: we don't recommend installing Docker Desktop because it doesn't play nicely with VMs. It's just a GUI, but the CLI is plenty for us.

> Note: you may find [this Docker cheat sheet](https://drive.google.com/file/d/1Ub7Q92fiGT8g2cuGeIDa8RPFepUFRsph/view?usp=drive_link) useful.

# How to clone our git repo
Run `git clone` and paste the url of the current repository. Example: `git clone https://github.com/VTAstrobotics/PHOENIX.git`. You may need to authenticate via `gh auth login`.

# How to run it
- Run the `Open Folder in Container` using the VSC command palette (`ctrl+shift+p`) and select the repository's top folder
  - Select the Dockerfile to build from (right now, `from Dockerfile`)

# Why is this so complicated?
The most basic command you can give a robot is to make a motor move. To do that, all you need is some way to power the motor. You could stick your laptop on the robot, but there are several issues with that; namely, your laptop is not made to control a robot. Instead, we use a microcontroller. A microcontroller is a small, lightweight computer that can power many motors.

We write code on our computer and then "copy" that code to the microcontroller, which will execute it. If our chosen microcontroller is an Arduino, all we really need is to install Arduino IDE.

So why can't we just do that?

## Why we can't just use Arduino IDE for everything

Some problems arise when we need to do more than move a motor. What about when we have to control multiple motors as part of multiple subsystems? Do image processing? Path planning? Many of these things need to be known to each other (for example, the drivetrain needs to receive data from the path planner). That is the role of ROS.

ROS (Robot Operating System) is just like Windows or MacOS for a robot. You may think of it as a management tool or a script manager.

To use ROS, we need to use Linux. Technically, they have a Windows-compatible version, but it sucks for many reasons. To use Linux, your two options are
1. Replace Windows or MacOS with Ubuntu
2. Install Ubuntu on top of Windows or MacOS and let it think it is its own machine (a "virtual machine")

Unless you are already experienced with Linux and have no need for Windows or MacOS-specific applications or have multiple computers, the first option is not suitable. It will do more harm than good.

Linux has a steep learning curve, but it is worth it. Linux is an OS like Windows or Mac designed for programmers. It makes work as a programmer much faster and easier. Once you get used to it, you won't want to go back.

So we have a VM with Ubuntu, but why git?

## Why git

Git is a version control software. I really can't do a better job explaining this than [this article does](https://geo-python-site.readthedocs.io/en/latest/lessons/L2/intro-to-GitHub.html).

The one addition I'll make is that branching is incredibly important. This is how multiple people can edit the same file at the same time without ever overwriting each other. Of course, if both change the same line of code, when you try to combine them you will have two differing ideas on what that line should be. That's okay, we can deal with that later. Merge conflicts aren't usually too difficult to resolve.

So we need version control, but why Docker?

## Why Docker
Docker is a containerization tool, which is kind of like a virtual machine except it only virtualizes the software (OS and up). So your VM actually has pretend USB ports (which your real USB port data can be forwarded to), but a container just needs permission to use your real USB ports.

We actually *need* Docker because the Jetson Nano, our main onboard computer, can't run any version of Ubuntu compatible with ROS2. Docker allows us to containerize and run whatever version of Ubuntu we want. To be honest, I don't fully understand why that works but running the same version of Ubuntu on the Jetson Nano doesn't. I mentioned that workaround in an interview, my interviewers laughed because they could relate and I ended up interning there.

Docker is really good regardless of the silly need for it is that it makes our code *portable* (meaning it can run on any device), accelerates development, scalable, isolated, and lightweight.

For example, let's say there are 10 people on our software subteam, and I branch and create this awesome feature that uses some new libraries and updates our version of current libraries. Now, I merge back to main and everyone else pulls. 

Now none of you can compile because you don't have those updated dependencies. So all of you have to figure out which libraries I downloaded, download them, then figure out the new versions you need of your libraries and update those. Oh, and while you were doing that 2 other people also merged to main with their own changes.

Instead, we containerize the entire codebase, so all the dependencies live in one place. You always have whatever dependencies you need, because they are managed by git and loaded in your container. Further, we can choose only the dependencies we need to go on the Jetson versus any other microcontroller, which will make our application in the end more lightweight.

So you see, Docker makes the setup process infinitely quicker and easier, and you should be glad you don't have to download a zillion dependencies manually.
