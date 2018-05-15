# 1.5 [TurtleBot2](http://www.turtlebot.com/turtlebot2/)
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.2 Ubuntu on Oracle VM](User_Inst_UbuntuOnOracleVM)
* [1.3 ROS on Ubuntu](User_Inst_ROSOnUbuntu)

In this tutorial it is explained how to setup the example robot [TurtleBot2](http://www.turtlebot.com/turtlebot2/).
*  Install the required [TurtleBot2](http://www.turtlebot.com/turtlebot2/) sources
```
$ sudo apt-get install ros-kinetic-turtlebot ros-kinetic-turtlebot-apps ros-kinetic-turtlebot-interactions ros-kinetic-turtlebot-simulator ros-kinetic-kobuki-ftdi ros-kinetic-ar-track-alvar-msgs ros-kinetic-turtlebot-gazebo
```

In the simplest scenario the `.urdf` as `robot_description` parameter and the `robot/name` parameter have to be published to the parameter server, whereas the `rosbridge_websocket` server and [file_server](https://github.com/siemens/ros-sharp/tree/master/ROS/file_server) are needed to set up the connection to [Unity](https://unity3d.com/).
* This is accomplished by the `publish_description_turtlebot2.launch` file (see [here](https://github.com/siemens/ros-sharp/blob/master/ROS/file_server/launch/publish_description_turtlebot2.launch))
* Copy this file to the folder `launch` of your `file_server` package.

----
© Siemens AG, 2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
