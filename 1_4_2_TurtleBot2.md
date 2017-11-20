# 1.4.2 [TurtleBot2](http://www.turtlebot.com/turtlebot2/)
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.2 Ubuntu on Oracle VM](1_2_UbuntuOnOracleVM.md)
* [1.3 ROS on Ubuntu](1_3_ROSOnUbuntu.md)

In this tutorial it is explained how to setup the example robot [TurtleBot2](http://www.turtlebot.com/turtlebot2/).
*  Install the required [TurtleBot2](http://www.turtlebot.com/turtlebot2/) sources
```
$ sudo apt-get install ros-kinetic-turtlebot ros-kinetic-turtlebot-apps ros-kinetic-turtlebot-interactions ros-kinetic-turtlebot-simulator ros-kinetic-kobuki-ftd ros-kinetic-ar-track-alvar-msgs ros-kinetic-turtlebot-gazebo
```

In the simplest scenario the `.urdf` as `robot_description` parameter and the `robot/name` parameter have to be published to the parameter server and the `rosbridge_websocket` server and [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) are needed to set up the connection to Unity.
* This is accomplished by this `getting_started3.launch` file:

```
<launch>

	<param name="robot/name" value="Turtlebot2"/>

	<include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch">
		<param name="port" value="9090"/>
	</include>

	<node name="file_server" pkg="file_server" type="file_server" output="screen"/>

	<include file="$(find turtlebot_gazebo)/launch/turtlebot_world.launch">
	</include>

</launch>
```

Let us take a look at each line in detail.

```
<param name="robot/name" value="Turtlebot2"/>
```
...defines a parameter on the parameter server that specifies the name of the robot because otherwhise the robot model won't be found by [Unity3D](https://unity3d.com/).
```
<include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch">
	<param name="port" value="9090"/>
</include>
```
...launches the `rosbridge_websocket` server on `http://${IP_ADDRESS_OF_ROS_MACHINE}:9090`. This is necessary for [this tutorial](3_1_ImportingURDFFromROS.md) to connect [Unity3D](https://unity3d.com/) to [ROS](http://www.ros.org/).
```
<node name="file_server" pkg="file_server" type="file_server" output="screen"/>
```
...launches the [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) node that runs a service that accepts file name requests that start with `package://` and are of type `.dae`, and responds with the contents of the file. See the [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) repository for more details. This is necessary for [this tutorial](3_1_ImportingURDFFromROS.md) to import the right files from [ROS](http://www.ros.org/) to [Unity3D](https://unity3d.com/).
```
<include file="$(find turtlebot_gazebo)/launch/turtlebot_world.launch">
</include>
```
...includes the standard `.launch` file for simulating the [TurtleBot2](http://www.turtlebot.com/turtlebot2/) in [Gazebo](http://gazebosim.org/). In additon this `.launch` file accomplishes the `robot_description` and `robot/name` parameters to be published to the parameter server.
* Copy this `getting_started3.launch` file to the folder `launch` in your [ROS](http://www.ros.org/) package.

[&leftarrow; Previous Tutorial: 1.4.1 NextageOpen](1_4_1_NextageOpen.md)<br />
[&rightarrow; Next Tutorial: 2. Application examples without ROS connection](2_ApplicationExamplesWithoutROSConnection.md)<br />
[:house:](Home.md)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
