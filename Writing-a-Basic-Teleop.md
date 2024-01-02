<h2 align="center">Objective: To program a robot for remote control</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Big picture](#big-picture)
- [Driver side](#driver-side)
  - [Connect the controller to your computer via USB](#connect-the-controller-to-your-computer-via-usb)
  - [Run the builtin joy publisher node](#run-the-builtin-joy-publisher-node)
- [Robot side](#robot-side)

# Prerequisites
To understand the content in this page, you should know
- Teleop means teleoperation, or telerobotic operation in the Lunabotics guidebook, which can be broken into tele (far away) and operation (functioning robot).
- Basic Linux commands (`cd`, `ls`, etc. (no pun intended))
- Basic object-oriented programming (C++ or Python are preferred)
- The majority of the content in the ROS2 tutorials up *through* [Writing a simple publisher and subscriber](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html).
  - If you don't walk through the recommended ROS2 tutorials before this one, be prepared to reference the following pages
    - [Configuring environment](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html)
    - [Understanding nodes](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html)
    - [Understanding topics](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html)
    - [Using `colcon` to build packages](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html)
    - [Creating a workspace](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html)
    - [Creating a package](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html) and of course,
    - [Writing a simple publisher and subscriber](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html)
- What [tank drive](https://xiaoxiae.github.io/Robotics-Simplified-Website/drivetrain-control/tank-drive/) and [arcade drive](https://frc1756-argos.github.io/ArgoBot-Drive-Training/tutorials/2/) are

# Big picture
To drive a robot, we need some way of telling it what we want it to do (i.e. go forward, turn, etc.). So the driver will hold a controller to direct the robot, whose commands are transmitted by a router from the device the controller is connected to --> the device controlling the robot. In practice, this may look like [this](https://docs.google.com/drawings/d/1HT3lQXEr-uI8kOzqQ2JinW0u8NdJnaiJYXuVlN5J8Cc/edit).

# Driver side

## Connect the controller to your computer via USB
If you have set up your computer using a VMWare Ubuntu virtual machine, as recommended in [[Software Setup]], first you should launch this VM. After it has *finished* launching, plug in the controller. You should see a prompt to connect it to your host or virtual machine. Choose the latter.

## Run the builtin joy publisher node
In a terminal with ros2 sourced, run `ros2 run joy joy_node`.
> Note: soon, I hope this will mean you simply must be in the developer Docker container. For now, you need ros2 installed and sourced on your VM.

After a few seconds, you should see a message in that terminal indicating the joy node has identified your controller and is successfully running. To be sure, open another terminal and run `ros2 topic echo joy`. This will show us what the joy topic is currently transmitting. Move the joysticks and press the buttons on the controller to verify everything is working properly.

The driver side is now set up. Feel free to disconnect the controller and kill the joy and echo nodes (`ctrl + C`) as we move on to the robot side.

# Robot side

## Create a workspace
## Create a package
## Create a simple subscriber
### Confirm they work (optional, though highly recommended)
### Networking step
## Modify subscriber to output to the motor controller
## Get test bot and test it out