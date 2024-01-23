<h2 align="center">Objective: To use bash to run a docker container.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Content](#no-spaces-in-tag)
  - [Custom Small](#custom-tag)

# Prerequisites
To understand the content in this page, you should know how to use
- Basic Linux commands (cd, ls, that kind of stuff)
- Basic Docker commands (docker build, run)
- Note that you do NOT need to know any bash :)

# How this changed our process
- Before: 
  - sudo docker build -t testbotdev -f dockerfile-name
  - [type in password]
  - [wait]
  - sudo ufw disable
  - sudo docker run -it --net=host --rm --privileged -v /dev/bus/usb:/dev/bus/usb testbotdev
  - [wait]
  - . install/setup.bash (I know I never forgot this step. Ever.)
  - [ready]
  - [ctrl + D to exit]
  - And of course, you wouldn’t forget to re-enable the firewall:
  - sudo ufw enable
- After:
  - ./startup dockerfile-name
  - [type in password]
  - [ wait]
  - [ready]
  - [ctrl + D to exit]

## <a name="custom-tag">Whatever text you want</a>

