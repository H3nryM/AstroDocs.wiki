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

NOTE: eventually Pico code will have a dedicated template in our repo to clone but that hasn't been setup yet
```
int clock_gettime(clockid_t unused, struct timespec *tp)
{
    uint64_t m = time_us_64();
    tp->tv_sec = m / 1000000;
    tp->tv_nsec = (m % 1000000) * 1000;
    return 0;
}
```
this code lets microROS call the clock_gettime function so that it can use the Picos provided clock functions in the way that it would expect. all of the math involved is just converting to the needed units.

you'll also need code to tell MicroROS how to use the serial communication interface
that code is longer and so I am linking to it until the template is made.\
[Header](https://github.com/camtriggerhappy/AutoTurretPico/blob/main/pico_uart_transport.h)
[file.cpp](https://github.com/camtriggerhappy/AutoTurretPico/blob/main/pico_uart_transport.c)

