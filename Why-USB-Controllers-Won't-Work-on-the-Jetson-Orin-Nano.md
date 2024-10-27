We have run into issues in the past with connecting usb controllers to our Jetson Orin Nano. The controllers we have tried in the past have all been Xbox controllers. These issues, however, are nonexistent on older Jetsons that run an older version of jetpack. The usb controllers are able to connect without any issues. The Jetson Orin Nano runs Jetpack 6.0, which is what we believe to be the source of these issues. We’ve tried changing permissions for the machine to connect to the controllers, but this didn’t work. Additionally, as referenced in the forums below, we tried changing some of the configuration settings on Linux as Jetpack 6.0 apparently doesn’t have certain config settings that a usb controller needs enabled. Changing these settings also didn’t seem to work. 

These are the forums that were referenced when deciding this issue:


https://forums.developer.nvidia.com/t/jetpack-6-0-microsoft-xbox-joystick-not-working-with-kernel-5-15/293005/2
https://forums.developer.nvidia.com/t/no-data-being-updated-from-joystick-in-o-p-of-sudo-jstest-dev-input-js0-solved/65985
https://forums.developer.nvidia.com/t/jetpack-6-0-issue-with-xbox-gamepad/276392

