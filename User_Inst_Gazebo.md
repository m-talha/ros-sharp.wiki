# 1.4 [Gazebo](http://gazebosim.org/) Setup for VM
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.2 Ubuntu on Oracle VM](User_Inst_UbuntuOnOracleVM)
* [1.3 ROS on Ubuntu](User_Inst_ROSOnUbuntu)

In this tutorial it is explained how to setup [Gazebo](http://gazebosim.org/) for robot simulation in [ROS](http://www.ros.org/).

**Note:** Due to the use of Oracle VM VirtualBox, there may occur a rendering issue with [Gazebo](http://gazebosim.org/). In order to avoid this, [Gazebo](http://gazebosim.org/) version 7.11.0 is used, which is provided in The OSRF repository.

 * Setup your computer to accept software from packages.osrfoundation.org and install the Gazebo7 packages.
```
$ sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
$ wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
$ sudo apt-get update
$ sudo apt-get install gazebo7
```
 * Install the required packages
```
$ sudo apt-get install libgazebo7-*
```
 * Make sure that you now have the wanted Gazebo version
```
$ gazebo --version
```

**Note:** Visit the [gazebosim](http://gazebosim.org/tutorials/?tut=ros_wrapper_versions) webpage and its [tutorial](http://gazebosim.org/tutorials?tut=install_ubuntu) page for more details.

----
© Siemens AG, 2018
Author: Berkay Alp Cakal (berkay_alp.cakal.ct@siemens.com)
