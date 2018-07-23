# 2.1 Importing a URDF from [ROS](http://www.ros.org/)
**Note:** This tutorial assumes that you have completed the tutorials in section [1. Installation and Configuration](../User_Inst/InstallationAndConfiguration).

* Launch the `publish_description_TurtleBot2.launch` file which was previously downloaded in the [1.5 TurtleBot2](../User_Inst/TurtleBot2) tutorial. This will launch `rosbridge_websocket` and `file_server`, and will publish the required `robot_description` and `robot/name` parameters to be captured by Unity.
```
$ roslaunch file_server publish_description_turtlebot2.launch
```
* In Unity go to `RosBridgeClient` > `Import URDF Assets...`
* In the dialog box, change the address to the IP address of `enp0s8` mentioned earlier in [tutorial 1.2](../User_Inst/UbuntuOnOracleVM)
* Change the port to `9090` as displayed in the `roslaunch` terminal. `ws://xxx.xxx.xxx.xxx:9090`<br />
![UrdfImporter](../img/User_App_ROS_ImportingURDFFromROS_URDFImporter.PNG)<br />
* Initiate the import by clicking the button `Read Robot Description`.

* The following dialog box appears<br />
![URDF Assets imported](../img/User_App_ROS_ImportingURDFFromROS_DialogBox.PNG)<br />
* Click `Yes`. This leads to a creation of a GameObject in the scene<br />
![Robot in Unity](../img/User_App_ROS_ImportingURDFFromROS_TurtleBot2.PNG)<br />


##### Next tutorial: [2.2 Gazebo Simulation Example](GazeboSimulationExample)

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
