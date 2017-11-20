# Animating a robot model using the topic `/joint_states`
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity3D on Windows](1_1_Unity3DOnWindows.md)
* [1.3 ROS on Ubuntu](1_3_ROSOnUbuntu.md)
* [1.4 Robot configuration](1_4_RobotConfiguration.md)
* [3.1 Importing URDF from ROS](3_1_ImportingURDFFromROS.md) using the robot [NextageOpen](http://nextage.kawada.jp/en/open/)

When launching the `getting_started2.launch` file (see [this tutorial](1_4_1_NextageOpen.md)), the `joint-state-controller` GUI containing sliders for each joint appears.<br />
Now we want to move the robot in [Unity3D](https://unity3d.com/) using the sliders of the `joint_state_publisher`.
Therefor, some additional scripts are needed:
* `JointStateManager.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `JointStateSubscriber.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `RosConnector.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `JointStatePatcher.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/UrdfPatcher`)

* Drag and drop the scripts `RosConnector.cs` and `JointStateSubscriber.cs` from the Project window to the Hierarchy window to the GameObject `ROSConnector`<br />
![GameObject ROSConnector](img/ROSConnector.PNG)<br />
* Drag and drop the script `JointStateManager.cs` from the Project window to the Hierarchy window to the GameObject of the robot [NextageOpen](http://nextage.kawada.jp/en/open/) imported above.
![JointStateManager](img/JointStateManager.PNG)<br />
* Drag and drop the script `JointStatePatcher.cs` from the Project window to the Hierarchy window to the GameObject `Patchers`<br />
* Drag and drop the robot you want to move from the Hierarchy window to the input `Urdf Model` in the Inspector Window of the GameObject `Patchers`<br />
![JointStateManager](img/Patchers.PNG)<br />

Now all required scripts are included and the model is ready to move.

* When the `Play` button in pressed, the ROS terminal will show that a client has connected:
```
[INFO] [1503941527.383088]: Client connected.  1 clients total.
[INFO] [1503941527.598069]: [Client 1] Subscribed to /joint_states
```
* In the Inspector window of the GameObject `Patchers` click on `Apply JointStateManagers`. This enables the robot in [Unity3D](https://unity3d.com/) to move.
* Now moving the sliders of the `joint_state_publisher` in  [ROS](http://www.ros.org/) moves the robot in [Unity3D](https://unity3d.com/)

[&leftarrow; Previous Tutorial: 3.2 Animating a robot model in Unity3D via ROS](3_2_AnimatingRobotModelInUnityViaROS.md)<br />
[&rightarrow; Next Tutorial: 3.2.2 Animating a robot model using /odom](3_2_2_AnimatingRobotModelUsingOdom.md)<br />
[:house:](Home.md)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
