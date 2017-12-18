# Animating a robot model using the topic `/odom`
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity3D on Windows](1_1_Unity3DOnWindows)
* [1.3 ROS on Ubuntu](1_3_ROSOnUbuntu)
* [1.4 Robot configuration](1_4_RobotConfiguration)
* [3.1 Importing URDF from ROS](3_1_ImportingURDFFromROS) using the robot [TurtleBot2](http://www.turtlebot.com/turtlebot2/)

When launching the `getting_started3.launch` file (see [this tutorial](1_4_2_TurtleBot2)), the [TurtleBot2](http://www.turtlebot.com/turtlebot2/) appears in its default world in [Gazebo](http://gazebosim.org/)
![Gazebo](img/Gazebo.PNG)<br />
Now we want to move the robot in [Unity3D](https://unity3d.com/) using [Gazebo](http://gazebosim.org/).
Therefor, some additional scripts are needed:
* `OdometryTransformManager.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `OdometrySubscriber.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `RosConnector.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `OdometryPatcher.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/UrdfPatcher`)

* Drag and drop the scripts `RosConnector.cs` and `OdometrySubscriber.cs` from the Project window to the Hierarchy window to the GameObject `ROSConnector`<br />
![GameObject ROSConnector](img/ROSConnector2.PNG)<br />
* Drag and drop the script `OdometryTransformManager.cs` from the Project window to the Hierarchy window to the GameObject of the robot [TurtleBot2](http://www.turtlebot.com/turtlebot2/) imported earlier (see [this tutorial](3_1_ImportingURDFFromROS)).
![OdometryTransformManager](img/OdometryTransformManager.PNG)<br />
* Drag and drop the script `OdometryPatcher.cs` from the Project window to the Hierarchy window to the GameObject `Patchers`<br />
* Drag and drop the robot you want to move from the Hierarchy window to the input `Urdf Model` in the Inspector Window of the GameObject `Patchers`<br />
![Patchers](img/Patchers2.PNG)<br />

Now all required scripts are included and the model is ready to move.

* When the `Play` button in pressed, the ROS terminal will show that a client has connected:
```
[INFO] [1509992186.325234, 946.910000]: Client connected.  1 clients total.
[INFO] [1509992186.567785, 947.160000]: [Client 1] Subscribed to /odom
```
* In the Inspector window of the GameObject `Patchers` click on `Apply OdometryManagers`. This enables the robot to move in [Unity3D](https://unity3d.com/).
* Now launch the teleoperation `.launch` file:
```
$ roslaunch turtlebot_teleop keyboard_teleop.launch
```
* Pressing the buttons described in the output of the teleoperation `launch` file will move the robot in [Gazebo](http://gazebosim.org/) and in [Unity3D](https://unity3d.com/).

[&leftarrow; Previous Tutorial: 3.2.1 Animating a robot model using /joint_states](3_2_1_AnimatingRobotModelUsingJointStates)<br />
[&rightarrow; Next Tutorial: 3.3 Importing a map from ROS using /joint_states](3_3_ImportingMapFromROS)<br />
[:house:](Home)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
