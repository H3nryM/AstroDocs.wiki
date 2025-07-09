<h2 align="center">Objective: To Reflash a knock off Canable.</h>

***
# Remember that everyone owns this documentation; if you find any errors or outdated information, you should fix it.
### Contents

# Prerequisites 
You need to have a Canable 2/ a knock off one.

# Step 1
You need to download the canable 2 (candlelight firmware)[https://canable.io/builds/]

# Step 2
You need to short the boot pins together as you plug in the canable. Only the two boot pins/pads.

# Step 3 
Flash the downloaded firmware
``` sudo dfu-util -d 0483:df11 -c 1 -i 0 -a 0 -s 0x08000000 -D canable-firmware.bin ```