# 2.2 [Gazebo](http://gazebosim.org/) Simulation Example
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity3D on Windows](User_Inst_Unity3DOnWindows)
* [1.2 Ubuntu on Oracle VM](User_Inst_UbuntuOnOracleVM)
* [1.3 ROS on Ubuntu](User_Inst_ROSOnUbuntu)
* [1.4 Gazebo Setup on VM](User_Inst_Gazebo)
* [1.5 TurtleBot2](User_Inst_TurtleBot2)
* [2.1 Importing a URDF from ROS](User_App_ROS_ImportingURDFFromROS)

## Overview
This application of [ROS#](https://github.com/siemens/ros-sharp) illustrates the communication between [Unity](https://unity3d.com/) and [ROS](http://www.ros.org/) in which the real time simulation takes place in [Gazebo](http://gazebosim.org/) on the [ROS](http://www.ros.org/) side. The following figure illustrates the general schema of the application.

![General Picture](img/User_App_ROS_GazeboSimulationExample_Blockdiagram.PNG)<br />

For simplicity, an existing [Gazebo](http://gazebosim.org/) simulation is used to simulate the [TurtleBot2](http://www.turtlebot.com/turtlebot2/) on the [ROS](http://www.ros.org/) side. The control signals are sent from [Unity](https://unity3d.com/) to [ROS](http://www.ros.org/). Furthermore, the outcomes of [ROS](http://www.ros.org/) are captured by [Unity](https://unity3d.com/) for illustrative purposes.  

* Messages to be sent by [Unity](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp):
 * `/sensor_msgs/joy`

* Topics to be subscribed by [Unity](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp):
 * `/odom`
 * `/joint_states`
 * `/camera/rgb/image_raw/compressed`

A joystick connected to [Unity](https://unity3d.com/) is used to control the [TurtleBot2](http://www.turtlebot.com/turtlebot2/). Messages of the type `/sensor_msgs/joy` are sent to the `rosbridge_websocket` to be captured by [ROS](http://www.ros.org/). The existing [Gazebo](http://gazebosim.org/) simulation for [TurtleBot2](http://www.turtlebot.com/turtlebot2/) requires messages of the type `/geometry_msgs/twist` on the [ROS](http://www.ros.org/) side. Therefore, the captured `/sensor_msgs/joy` messages are converted into `/geometry_msgs/twist` messages. This is accomplished by the [ROS](http://www.ros.org/) node `joy_to_twist`.

The [Gazebo](http://gazebosim.org/) simulation publishes the topics `/odom`, `/joint_states` and `/camera/rgb/image_raw/compressed`, which are captured by [Unity](https://unity3d.com/) using `rosbridge_websocket`. Finally, the captured messages are linked to the URDF model in [Unity](https://unity3d.com/).

## Preparation
### Setting up the [Unity](https://unity3d.com/) scene

* Compose the Unity scene `GazeboSimulationScene` by following [this video](https://youtu.be/Oby36fUCg5Y).
* You can use [Assets/RosSharp/Scenes/GazeboSimulationScene.unity](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scenes/GazeboSimulationScene.unity) for reference. Please note that all  meshes and textures of the robot are missing in that scene since they are not included in [RosSharp.unitypackage](https://github.com/siemens/ros-sharp/releases/download/v1.2a/RosSharp.unitypackage). Instead, you should have already imported these resources into your Unity project as described in [the previous tutorial](https://github.com/siemens/ros-sharp/wiki/User_App_ROS_ImportingURDFFromROS).


<!--- * Create an empty GameObject in the scene. Please rename it `RosConnector` for convenience. Click on `Add Component`, and add `RosConnector.cs`. Change the `Ros Bridge Server Url` to the address to the IP address of `enp0s8` mentioned earlier in [this tutorial](User_Inst_UbuntuOnOracleVM). `ws://xxx.xxx.xxx.xxx:9090`<br />

* In the same game object `RosConnector`, click on `Add Component` again and add `UrdfPatcher.cs`. Please link the urdf model to the `UrdfPatcher` by dragging the object `turtlebot` and dropping it into the slot `Urdf Model`.

* Create another empty game object in the scene. Please rename it `JointStateReceiver` for convenience. Click on `Add Component`, and add `JointStateReceiver.cs`.

* In the game object `RosConnector` change the settings as follows:

![RosConnector](img/RosConnector3.PNG)<br />

* please drag the game object `JointStateReceiver` into the corresponding field in the `Urdf Patcher`.

* Click `Apply`


* Create another empty game object in the scene. Please rename it `JoyProvider` for convenience. Click on `Add Component`, and add `JoyProvider.cs`. Change the field `Frame Id` to `Unity`.

* In the same game object `JoyProvider`, click on `Add Component` and add `JoyAxisReader.cs`. Repeat this again, so that you will have two joy axis component to be published. One joy axis component will be used for linear velocity, other joy axis component will be used for angular velocity. Please change the fields `Name` to `Horizontal` and `Vertical`, so that joystick inputs will be linked to the ROS# components.

* In the game object `RosConnector`, click on `Add Component`, and add `UnityTimePublisher.cs`. Change the field `Topic` as `/joy`. Then drag the game object `JoyProvider` and drop it into the field `Message Provider`.

* Click on the object `turtlebot`, you should see a component `Pose Receiver` after patching urdf. Change the field `Pose Message Type` to `Navigation Odometry`.  

* In the game object `RosConnector`, click on `Add Component`, and add `Subscriber.cs`. Change the field `Topic` to `/odom`. Please link the urdf model to the `Subscriber` by dragging the object `turtlebot` and dropping it into the slot `MessageReceiver`.

* Go to `turtlebot/base_footprint/base_link`. You will see that there are two joints named as `wheel_left_link` and `wheel_right_link`.

* ( In the game object `RosConnector`, click on `Add Component`, and add `Subscriber.cs`. Change the field `Topic` to `/joint_states`. Please link the urdf model to the `Subscriber` by dragging the game object `JointStateReceiver` and dropping it into the slot `MessageReceiver`.)

* Go to `turtlebot/base_footprint/base_link`. Right-click on `camera_rgb_frame`, and add `3D Object/Plane`. Please rename it `ImageReceiver` for convenience.

* In the game object `ImageReceiver`, click on `Add Component`, and add `ImageReceiver.cs`. In the field `Transform`, please set `Position` as [0, 0, 3],  `Rotation` as [90, 0, 0] and `Scale` as [0.1, 1, 0.1].

* In the game object `RosConnector`, click on `Add Component`, and add `Subscriber.cs`. Change the field `Topic` to `/camera/rgb/image_raw/compressed`. Please link the urdf model to the `Subscriber` by dragging the object `ImageReceiver` and dropping it into the slot `MessageReceiver`. Change the field `Time Step` to `0.05`.--->

### Setting up ROS
* Make sure that you followed [this](https://github.com/siemens/ros-sharp/wiki/User_Inst_Gazebo) and [this](User_Inst_TurtleBot2) tutorial.
* Place the folder `gazebo_simulation_scene` (from [here](https://github.com/siemens/ros-sharp/tree/master/ROS)) inside the `src` folder of your workspace and rebuild your workspace.
* In the directory `gazebo_simulation_scene/scripts` make  the file `joy_to_twist.py` executable by running
```
chmod +x joy_to_twist.py
```
* Run the following command in your terminal:
```
$ roslaunch gazebo_simulation_scene gazebo_simulation_scene.launch
```
This will launch `rosbridge_websocket`, `file_server`, `joy_to_twist`, `rqt_graph` and a [Gazebo](http://gazebosim.org/) simulation of the [TurtleBot2](http://www.turtlebot.com/turtlebot2/) in the default `turtlebot_world`

## Execution

As soon as all ROS nodes are launched, the robot in both simulations is ready to move.
* Make sure that the joystick is connected to [Unity](https://unity3d.com/), which can be verified by checking the [Unity](https://unity3d.com/) console.
* When the `Play` button in pressed, the [ROS](http://www.ros.org/) terminal will show that a client has connected and subscribes to some topics:
```
[INFO] [1520503573.897354, 57.560000]: Client connected.  1 clients total.
[INFO] [1520503574.689767, 58.330000]: [Client 0] Subscribed to /camera/rgb/image_raw/compressed
[INFO] [1520503574.697262, 58.340000]: [Client 0] Subscribed to /joint_states
[INFO] [1520503574.736412, 58.380000]: [Client 0] Subscribed to /odom
```
* After clicking the refresh button in the `rqt_graph`, a network similar to the following figure appears:
![rqt_graph](img/User_App_ROS_GazeboSimulationExample_RQTGraph.PNG)<br />
It can be seen here that the topic`/sensor_msgs/joy` is published by [Unity](https://unity3d.com/), whereas the topics `/odom`, `/joint_states` and `/camera/rgb/image_raw/compressed` are subscribed by [Unity](https://unity3d.com/) using `rosbridge_websocket`.
* Pressing the buttons of the controller will move the robot in [Gazebo](http://gazebosim.org/) and in [Unity](https://unity3d.com/). Furthermore, the camera image of the [TurtleBot2](http://www.turtlebot.com/turtlebot2/) in [Gazebo](http://gazebosim.org/) is projected onto a plane in [Unity](https://unity3d.com/) for illustrative purposes.
![playbutton](img/User_App_ROS_GazeboSimulationExample_Execution.PNG)<br />

The whole process of preparation and execution can be seen in [this video](https://youtu.be/Oby36fUCg5Y).

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
