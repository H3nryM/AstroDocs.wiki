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

Let’s Get Started
So you have a Dockerfile, but you’ve gotten tired of typing in docker build and docker run. Over and over. Now, we’ll shorten this to just one command. In fact, it’s so simple that you can turn this into a keyboard shortcut if you’d like.

Writing the Basic Script
Basic bash scripting is pretty easy. Since we don’t want to do anything too fancy, this is little more than a newline-separated (press enter) list of commands. Genuinely, all you need to do is:

- Create a new text file with a list of commands that you want to run. Example:
  - `docker build -t mytag .`
  - `docker run mytag`
- Now, tell Linux “hey, this file is a bash script” by using the shebang interpreter directive on the first line of the file.
  - `#!/bin/bash`
- Exit and save your file. Now make it an executable
  - `chmod u+x your-text-file`
- Run file
  - `./your-text-file`
And you’re done!


