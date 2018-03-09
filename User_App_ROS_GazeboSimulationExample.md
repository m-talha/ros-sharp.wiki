# 2.2 Gazebo Simulation Example
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [2.1 Importing a URDF from ROS](User_App_ROS_ImportingURDFFromROS)

## Overview
This application of ROS# illustrates the communication between Unity3D and ROS in which the real time simulation takes place in Gazebo on the ROS side. The following figure illustrates the general schema of the application.

![General Picture](img/Blockdiagram.PNG)<br />

For simplicity, an existing Gazebo simulation is used to simulate the TurtleBot2 on the ROS side. The control signals are sent from Unity3D to ROS and the outcomes of ROS are captured by Unity3D for illustrative purposes.  

* Messages to be sent from Unity3D using ROS#:
 * `/sensor_msgs/joy`

* Topics to be subscribed by Unity3D using ROS#:
 * `/odom`
 * `/joint_states`
 * `/camera/rgb/image_raw/compressed`

A joystick connected to Unity3D is used to control the TurtleBot2. Messages of the type `/sensor_msgs/joy` are sent to the `rosbridge_websocket` to be captured by ROS. The existing Gazebo simulation for TurtleBot2 requires messages of the type `/geometry_msgs/twist` on the ROS side. Therefore, the captured `/sensor_msgs/joy` messages are converted into `/geometry_msgs/twist` messages. This is accomplished by the ROS node `joy_to_twist`.

The Gazebo simulation publishes the topics `/odom`, `/joint_states` and `/camera/rgb/image_raw/compressed`, which are captured by Unity3D using `rosbridge_websocket`. Finally, the captured messages are linked to the URDF model in Unity3D.

## Preparation
### Setting up the Unity3D scene: Linking URDF to [ROS#](https://github.com/siemens/ros-sharp)

* Import the Unity3D scene `GazeboSimulationScene.unity` from [here](https://github.com/siemens/ros-sharp/releases) and the required Unity3D scene will be complete and ready to use.
* **OR:** Create the Unity3D scene by hand by reproducing the steps in [this video](https://youtu.be/Oby36fUCg5Y) to learn more about particular components and how they interact.
* Make sure that you followed [this tutorial](User_App_ROS_ImportingURDFFromROS). You should already have the URDF model imported into Unity3D.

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
* Make sure that you followed [this tutorial](TODO). You should already have Gazebo and the TurtleBot2 packages installed.  

<!--- **Note:** Due to the use of Oracle VM VirtualBox, there may occur a rendering issue with Gazebo. In order to avoid this, Gazebo with version 7.11.0 is used, which is provided in The OSRF repository.

* Setup your computer to accept software from packages.osrfoundation.org.
```
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
```

* Setup keys
```
wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
```

* Install Gazebo
```
sudo apt-get update
```
```
sudo apt-get install gazebo7
```

* Install the required libraries
```
sudo apt-get install libgazebo7-*
```

* Make sure that you have the Gazebo with version 7.11.0
```
gazebo - version
```

**Note:** You can visit the corresponding [gazebosim](http://gazebosim.org/tutorials/?tut=ros_wrapper_versions) webpage and its [tutorial](http://gazebosim.org/tutorials?tut=install_ubuntu) page for detailed information.--->
* Place the folder `gazebo_simulation_scene` (from [here](https://youtu.be/Oby36fUCg5Y)) inside the `src` folder of your workspace and re-build your workspace.
* Run the following command in your terminal:
```
$ roslaunch gazebo_simulation_scene gazebo_simulation_scene.launch
```
This will launch `rosbridge_websocket`, `file_server`, `joy_to_twist`, `rqt_graph` and a Gazebo simulation of the TurlteBot2 in the default `turtlebot_world`

## Execution

As soon as all ROS nodes are launched, the robot in both simulations is ready to move.
* Make sure that the joystick is connected to Unity, which can be verified by looking at Unity console.
* When the `Play` button in pressed, the ROS terminal will show that a client has connected and subscribes to some topics:
```
[INFO] [1520503573.897354, 57.560000]: Client connected.  1 clients total.
[INFO] [1520503574.689767, 58.330000]: [Client 0] Subscribed to /camera/rgb/image_raw/compressed
[INFO] [1520503574.697262, 58.340000]: [Client 0] Subscribed to /joint_states
[INFO] [1520503574.736412, 58.380000]: [Client 0] Subscribed to /odom
```
* After clicking the refresh button in the `rqt_graph`, a network similar to the following figure appears:
![rqt_graph](img/rqt_graph.PNG)<br />
It can be seen here that the topic`/sensor_msgs/joy` is published by Unity, whereas the topics `/odom`, `/joint_states` and `/camera/rgb/image_raw/compressed` are subscribed by Unity using `rosbridge_websocket`.
* Pressing the buttons of the controller will move the robot in [Gazebo](http://gazebosim.org/) and in [Unity](https://unity3d.com/). Furthermore, the camera image of the TurtleBot2 in Gazebo is projected onto a plane in Unity for illustrative purposes.
![playbutton](img/scene1_playbutton.PNG)<br />

The whole process of preparation and execution can be seen in [this video](https://youtu.be/Oby36fUCg5Y).

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
