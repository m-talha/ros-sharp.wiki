# 1.3 [ROS](http://www.ros.org/) on Ubuntu
* Follow [this tutorial](http://wiki.ros.org/kinetic/Installation/Ubuntu) to install [ROS](http://www.ros.org/) Kinetic
* Follow [this tutorial](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) to install and configure the  [ROS](http://www.ros.org/) environment

## [ROS](http://www.ros.org/) setup hints
* Install `rosbridge-suite` via
```
sudo apt-get install ros-kinetic-rosbridge-server
```
See http://wiki.ros.org/rosbridge_suite for further information.
* Place the [file_server](https://github.com/siemens/ros-sharp/tree/master/ROS/file_server) package in the `src` folder of your catkin workspace
* Build by running `$ catkin_make` from the root folder of your catkin workspace

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
