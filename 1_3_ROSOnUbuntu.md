# 1.3 [ROS](http://www.ros.org/) on Ubuntu
* follow [this tutorial](http://wiki.ros.org/kinetic/Installation/Ubuntu) to install [ROS](http://www.ros.org/) Kinetic
* follow [this tutorial](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) to install and configure the  [ROS](http://www.ros.org/) environment

## [ROS](http://www.ros.org/) setup hints
* Install `rosbridge-suite` via
```
sudo apt-get install ros-kinetic-rosbridge-server
```
See http://wiki.ros.org/rosbridge_suite for further info.
* Place the [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) package in the `src` folder of your catkin workspace
* Build by running `$ catkin_make` from the root folder of your catkin workspace

[&leftarrow; Previous Tutorial: 1.2 Ubuntu on Oracle VM](1_2_UbuntuOnOracleVM.md)<br />
[&rightarrow; Next Tutorial: 1.4 Robot configuration](1_4_RobotConfiguration.md)<br />
[:house:](Home.md)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
