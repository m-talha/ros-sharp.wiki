# 2.1 Importing a URDF from [ROS](http://www.ros.org/)
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity3D on Windows](User_Inst_Unity3DOnWindows)
* [1.2 Ubuntu on Oracle VM](User_Inst_UbuntuOnOracleVM)
* [1.3 ROS on Ubuntu](User_Inst_ROSOnUbuntu)
* [1.4 Gazebo Setup on VM](User_Inst_Gazebo)
* [1.5 TurtleBot2](User_Inst_TurtleBot2)

In the simplest scenario, the `.urdf` data has to be published to the parameter server as `robot_description` parameter, whereas the `rosbridge_websocket` server and the `file_server` are needed to set up the connection to [Unity](https://unity3d.com/).

* This is accomplished by the `publish_description_TurtleBot2.launch` file located in the ROS package `file_server` mentioned earlier in [this tutorial](https://github.com/siemens/ros-sharp/wiki/User_Inst_TurtleBot2).

* Launch the `publish_description_TurtleBot2.launch` file:
```
$ roslaunch file_server publish_description_turtlebot2.launch
```
This will launch `rosbridge_websocket`, `file_server` and will publish the required `robot_description` parameter to be captured by [Unity](https://unity3d.com/).

* In Unity go to `RosBridgeClient` > `Import URDF Assets...` and a dialog box appears.
* Change the address to the IP address of `enp0s8` mentioned earlier in [this tutorial](User_Inst_UbuntuOnOracleVM) and the port to `9090` as displayed in the `roslaunch` terminal. `ws://xxx.xxx.xxx.xxx:9090`<br />
![UrdfImporter](img/User_App_ROS_ImportingURDFFromROS_URDFImporter.PNG)<br />
* Clicking the button `Read Robot Description` initiates the import.

* The following dialog box appears<br />
![URDF Assets imported](img/User_App_ROS_ImportingURDFFromROS_DialogBox.PNG)<br />
* Clicking `Yes` leads to a creation of a GameObject in the scene<br />
![Robot in Unity](img/User_App_ROS_ImportingURDFFromROS_TurtleBot2.PNG)<br />

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
