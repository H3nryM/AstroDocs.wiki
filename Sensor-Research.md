<h2 align="center">Objective: To document researching sensors for our use.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Cameras](#cameras)
  - [Intel Realsense](#intel-realsense)
  - [Orbecc Astra](#orbecc-astra)
  - [Raspberry Pi camera](#raspberry-pi-camera)
  - [ZED Stereo](#zed-stereo)
- [Light sensors](#light-sensors)
- [Sound sensors](#sound-sensors)
- [Proximity sensors](#proximity-sensors)
- [Tactile sensors](#tactile-sensors)

# Prerequisites
You should have read the guidebook, or at least the [[Guidebook Summary]]. Some Can's and Can'ts are reproduced below:
|                             Can's                               |                             Can'ts                            |
|:---------------------------------------------------------------:|:-------------------------------------------------------------:|
| Use Bluetooth 2.4 GHz                                           | Exceed 2.5mW EIRP with Bluetooth Class 2 or 3                 |
| Use ISM non-licensed radio frequencies outside of 2.4 GHz range | Use Bluetooth Class 1                                         |
|                                                                 | Detect walls with any sensor                                  |

# Cameras
We ended up buying the [Intel Realsense D435i](https://www.intelrealsense.com/depth-camera-d435i/). I think we own 2, but maybe 3.

## Intel Realsense
|                             Pros                                |                              Cons                             |
|:---------------------------------------------------------------:|:-------------------------------------------------------------:|
| Works well with ROS2                                            | Expensive                                                     |
| High quality                                                    | Large                                                         |
|                                                                 | Losing Intel support                                          |
https://www.intelrealsense.com/depth-camera-d435i/

## Orbecc Astra
|                             Pros                                |                              Cons                             |
|:---------------------------------------------------------------:|:-------------------------------------------------------------:|
| Small                                                           | Less direct support                                           |
| Cheap                                                           | Outdated drivers                                              |
| Straightforward                                                 |                                                               |
https://shop.orbbec3d.com/Astra

## Raspberry Pi camera
|                             Pros                                |                              Cons                             |
|:---------------------------------------------------------------:|:-------------------------------------------------------------:|
| Small                                                           | May be too simple                                             |
| Very cheap                                                      | May be difficult to use with non-Pi boards                    |
| Straightforward                                                 |                                                               |
https://www.raspberrypi.com/products/camera-module-v2/

## ZED Stereo
|                             Pros                                |                              Cons                             |
|:---------------------------------------------------------------:|:-------------------------------------------------------------:|
| Highly customizable                                             | Very expensive                                                |
| [Lots of ROS2 support](https://www.stereolabs.com/docs/ros2/)   | May be more than we need                                      |
https://www.stereolabs.com/zed-2/

# Light sensors
# Sound sensors
# Proximity sensors
# Tactile sensors