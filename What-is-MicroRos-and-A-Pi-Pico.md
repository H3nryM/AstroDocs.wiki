<h2 align="center">Objective: To provide a documentation page template.</h>

***
# Remember that everyone owns this documentation and if you find any errors or out of date information you should fix it.
### Contents
- [Prerequisites](#prerequisites)
- [Content](#no-spaces-in-tag)
- [MicroROS](#MicroROS)
- [Pico](#Pico)
- [MicroROSpt2](#MicroROSpt2)

# Prerequisites
To understand the content on this page, you should know how to
- Read
- basic understanding of ROS2. What is at a high level a topic/message/node?

# Content
For this Page we are mostly concerned with the MicroROS Agent node and the MicroROS Node.
![Pico drawio(1)](https://github.com/user-attachments/assets/17a5248b-8fd9-41d4-a090-ac736bcdc1ee)

# MicroROS
For our purposes we can consider the MicroROS agent a black box that turns everything sent on a given serial port into ROS2 topics and messages.


# Pico
The Pico is the microcontroller that we are using to replace our Arduinos. It is significantly more technically capable compared to the Arduinos. Because of this boost in technical performance we can now use MicroROS.

# MicroROSpt2

MicroROS is a software framework that with some configuration allows for microcontrollers to run full ROS programs and be written in the same way you would write any other ROS code for a project. 
Since MicroROS isn't written strictly for the Pico we have to provide some interfaces such as how to transmit serial data and how to read the time. Other than that the package just works.

# Further reading
[Pico C++ sdk](https://datasheets.raspberrypi.com/pico/raspberry-pi-pico-c-sdk.pdf)
[Microros publisher subscriber example](https://micro.ros.org/docs/tutorials/programming_rcl_rclc/pub_sub/)
