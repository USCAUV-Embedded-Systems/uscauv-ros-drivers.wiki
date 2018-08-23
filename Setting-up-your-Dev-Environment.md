Welcome to USC AUV!  This guide will walk you through setting up your development environment so that you can build code locally and send it to the robot to be run.  It is assumed that you have a basic level of command line and programming experience for this tutorial.  If you've taken CS103 or an equivalent EE or ITP class, you should be OK.

## Introduction

Here at AUV, we use the ROS (Robot Operating System) framework to allow pieces of our robot to talk to each other.  The "operating system" name is kind of a misnomer; first and foremost ROS is a library that allows different processes to send messages and data to each other easily.  It also has a program to build your code ("catkin"), and a library to handle common geometry problems that occur in robotics.

This repository contains several ROS nodes, each containing a process that forms part of the robot. To build it, you'll need to get the right operating system, install ROS, and finally, clone our code.

## Setting Up ROS

Sadly, ROS currently requires a Linux environment to run.  Due to how the networking is configured, it also can't be run out of a virtual machine; it has to be run on your primary operating system.  We here at AUV recognize the right to operating system choice, and try to accommodate whatever your preferred OS may be. <sup><s>windows rules</s></sup>

Try to get the latest version of ROS (currently Melodic) but the past two versions, Kinetic and Lunar, should also be fine.  Make sure to install the `desktop-full` version.

For Windows users, you will need to install [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (WSL), and run ROS using it.  It's actually pretty cool, it sets up a command-line version of Ubuntu nested inside your Windows install, without the annoyance and resource usage of a virtual machine.  Install the Ubuntu distro from the Windows store, and install [the official ROS Ubuntu packages](http://wiki.ros.org/Installation/Ubuntu).

For Mac users, there is no official ROS version available, but a helpful person wrote [a script to build and install it for you](https://github.com/mikepurvis/ros-install-osx).  Follow the instructions on that page to get ROS going.

For Linux users, [prebuilt ROS packages](http://wiki.ros.org/melodic/Installation) are available for Ubuntu, Debian and Arch.  If you use a different distro, you'll have to search around for unofficial ROS packages, or [build it from source](http://wiki.ros.org/melodic/Installation/Source).

If you absolutely cannot use your main OS to run ROS, using a Linux VM is an option -- but beware that unless you can get bridged mode networking to work (I couldn't), then you will be able to build and upload code, but not actually run it.  You'll have to borrow someone else's computer for testing. 

After you finish the guide for your system, you should have ROS installed, and commands like `rosrun` and `roscore` should be available on the command line.  Don't forget to add ROS's `setup.bash` to your bashrc.

Lastly, if you haven't done any ROS tutorials yet and haven't used it before, be sure to go through the tutorials recommended by the club.

## Cloning the Code

First, make a directory for your ROS workspace (if you haven't already):
```sh
mkdir ~/auv_ws
mkdir ~/auv_ws/src
```

Next, go to the `src` folder and clone this repository and the launch configurations repository: 
```sh
cd ~/auv_ws/src
git clone http://github.com/USCAUV-Embedded-Systems/uscauv-ros-drivers.git
git clone http://github.com/USCAUV-Embedded-Systems/launch-configs.git
```

## Building the Code

Now, try a build using `catkin_make`.  This will also create the `devel` and `bin` folders to put built files in.
```sh
cd ~/auv_ws
catkin_make
```
Hopefully, that should complete successfully, and build all of AUV's drivers.

Lastly, load the ROS nodes you just built into your current environment:
```sh
source devel/setup.bash
```

Now, you should be able to run our code using our launch file!
```sh
roslaunch src/launch-configs/uscturtle.launch
```
