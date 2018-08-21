Welcome to USC AUV!  This guide will walk you through setting up your development environment so that you can build code locally and send it to the robot to be run.  It is assumed that you have a basic level of command line and programming experience for this tutorial.  If you've taken CS103 or an equivalent EE or ITP class, you should be OK.

## Introduction

Here at AUV, we use the ROS (Robot Operating System) framework to allow pieces of our robot to talk to each other.  The "operating system" name is kind of a misnomer; first and foremost ROS is a library that allows different processes to send messages and data to each other easily.  It also has a program to build your code ("catkin"), and a library to handle common geometry problems that occur in robotics.

This repository contains several ROS nodes, each containing a process that forms part of the robot. To build it, you'll need to get the right operating system, install ROS, and finally, clone our code.

## Getting the Right OS