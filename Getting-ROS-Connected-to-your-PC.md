When trying to get your PC linked to a Pi as the ROS master, there are three important names/IP addresses to set up: 
- what the master node calls itself
- what your PC calls the master node by
- the name your PC calls the master node

### Master Name

All three of these have to be set properly for things to work.  The first name is what's printed out during startup of roscore on the master node:
```
started roslaunch server http://raspberrypi:39280/
```
By default, it's usually the hostname of the master node.  The computer you want to connect must be able to resolve the master node by that hostname.  The easiest way to make this happen is to use the hosts file.  Since my master node has an IP of `192.168.0.130`, I added the following line to `/etc/hosts/`:
```
192.168.0.130   raspberrypi
```

### Master URI
Next, you will have to set a variable in your shell, `ROS_MASTER_URI`, to tell ROS programs where to look for their master node.  My master node has the hostname `raspberrypi`, so I will run the following 
```bash
export ROS_MASTER_URI=http://raspberrypi:11311/
```

### Your PC's IP Address
Lastly, you have to set up the name that your computer refers to itself by.  If this is incorrect, then your computer will be able to send data to ROS just fine, but when the master node tries to reply back, it won't know where to send things and nodes on your PC won't get any data.

First, find out your PC's IP address.  On Windows you can use ipconfig in a command prompt, and on mac you can look in network settings. 

Now, set `ROS_IP` to that IP address.  My IP is 192.168.0.108, so I will run:
```bash
export ROS_IP=192.168.0.108
```
