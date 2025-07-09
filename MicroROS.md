<h2 align="center">Objective: To document using MicroROS for Astrobotics.</h>

***
# Remember that everyone owns this documentation and if you find any errors or out of date information you should fix it.
### Contents
- [Prerequisites](#prerequisites)
- [Setup](#setup)

# Prerequisites
To understand the content on this page, you should have clicked through [the MicroROS page](https://micro.ros.org/). This gives you necessary background knowledge.

# Setup
If you get a linker error complaining about finding the MicroROS library, i.e. (`/home/astro-dev/.pico-sdk/toolchain/13_2_Rel1/bin/../lib/gcc/arm-none-eabi/13.2.1/../../../../arm-none-eabi/bin/ld: cannot find -lmicroros: No such file or directory`), check that you have the `libmicroros.a` file in your `libmicroros` folder. See [the pico template repository](https://github.com/VTAstrobotics/micro_ros_raspberrypi_pico_sdk) for an example. In my case, I was able to download the `libmicroros.a` file and add it to the `libmicroros` folder to resolve this issue.