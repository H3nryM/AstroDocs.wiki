<h2 align="center">Objective: To learn to write MicroROS code</h>

***
# Remember that everyone owns this documentation and if you find any errors or out of date information you should fix it.
### Contents
- [Prerequisites](#prerequisites)
- [Content](#Introduction)
- [Actual Code](#Actual-Code)

# Prerequisites
To understand the content on this page, you should know how to
- use ROS2 at a high level, Nodes, Topics, and messages.
- basic understanding of C++ 

# Introduction
In MicroROS code, particularly for the Raspberry Pi pico, we need to provide some code before we do anything else. MicroROS is designed to work on any microcontroller, consequently, it has no idea how to send serial messages or get the current time.
![Pico drawio(1)](https://github.com/user-attachments/assets/7a23c340-3777-438e-9684-e6deeb4972cc)

We can see in the diagram that we need serial communications (with timestamps) to have any level of communication.

#Actual Code
