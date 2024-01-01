<h2 align="center">Objective: To program a robot for remote control</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Setup](#setup)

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

# Driver side
## Connect USB controller to your computer
### Send it to VM
## Run the builtin joy publisher node
### Echo it to understand the output and confirm it works with the controller
### Realize we have an enum that helps interact with it

# Robot side
## Create a workspace
## Create a package
## Create a simple subscriber
### Confirm they work (optional, though highly recommended)
### Networking step
## Modify subscriber to output to the motor controller
## Get test bot and test it out