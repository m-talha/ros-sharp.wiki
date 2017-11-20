# 1.4.1 [NextageOpen](http://nextage.kawada.jp/en/open/)
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.2 Ubuntu on Oracle VM](1_2_UbuntuOnOracleVM.md)
* [1.3 ROS on Ubuntu](1_3_ROSOnUbuntu.md)

In this tutorial it is explained how to setup the example robot [NextageOpen](http://nextage.kawada.jp/en/open/).
*  Clone the `rtmros_nextage` repository into the `src` folder of your catkin workspace to get the [NextageOpen](http://nextage.kawada.jp/en/open/) sources
```
git clone https://github.com/tork-a/rtmros_nextage
```

In the folder `rtmros_nextage/nextage_description/urdf` you can find the `.urdf` file of the robot `NextageOpen.urdf`. Furthermore, the meshes are contained in the folder `rtmros_nextage/nextage_description/urdf/meshes` .

In the simplest scenario the `.urdf` as `robot_description` parameter and the `robot/name` parameter have to be published to the parameter server and the `rosbridge_websocket` server and [`file_server`](https://github.com/siemens/ros-sharp/tree/master/file_server) are needed to set up the connection to [Unity3D](https://unity3d.com/).
* This is accomplished by this `getting_started2.launch` file:
```
<launch>
	<arg name="gui" default="true"/>

	<param name="robot/name" value="NextageOpen"/>
	<param name="robot_description" textfile="$(find nextage_description)/urdf/NextageOpen.urdf"/>
	<param name="use_gui" value="$(arg gui)"/>

	<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher"/>
	<node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>

	<include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch">
		<param name="port" value="9090"/>
	</include>

	<node name="file_server" pkg="file_server" type="file_server" output="screen"/>
</launch>
```
Let us take a look at each line in detail.

```
<arg name="gui" default="true"/>
```
...defines an argument that controls whether or not the `joint-state-controller` displays a GUI that consists of sliders to specify the position of each joint and will be used later in [this tutorial](3_2_AnimatingRobotModelInUnityViaROS.md).
```
<param name="robot/name" value="NextageOpen"/>
```
...defines a parameter on the parameter server that specifies the name of the robot because otherwhise the robot model won't be found by [Unity3D](https://unity3d.com/).
```
<param name="robot_description" textfile="$(find nextage_description)/urdf/NextageOpen.urdf"/>
```
...makes the URDF of the robot available on the parameter server. This is necessary for [this tutorial](3_1_ImportingURDFFromROS.md) to import the URDF.
```
<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher"/>
<node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>
```
...publishes the joint states of the robot on the `/joint_states` topic that will be used later in [this tutorial](3_2_AnimatingRobotModelInUnityViaROS.md) to animate the robot model in [Unity3D](https://unity3d.com/).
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
* Copy this `getting_started2.launch` file to the folder `launch` in your [ROS](http://www.ros.org/) package.

[&leftarrow; Previous Tutorial: 1.4 Robot configuration](1_4_RobotConfiguration.md)<br />
[&rightarrow; Next Tutorial: 1.4.2 TurtleBot2](1_4_2_TurtleBot2.md)<br />
[:house:](Home.md)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
