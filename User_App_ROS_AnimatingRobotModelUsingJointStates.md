# 3.2.1 Animating a robot model using the topic `/joint_states`
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity3D on Windows](User_Inst_Unity3DOnWindows)
* [1.3 ROS on Ubuntu](User_Inst_ROSOnUbuntu)
* [1.4 Robot configuration](User_Inst_RobotConfiguration)
* [3.1 Importing URDF from ROS](User_App_ROS_ImportingURDFFromROS) using the robot [NextageOpen](http://nextage.kawada.jp/en/open/)

When launching the `getting_started2.launch` file (see [this tutorial](User_Inst_NextageOpen)), the `joint-state-controller` GUI containing sliders for each joint appears.<br />
Now we want to move the robot in [Unity3D](https://unity3d.com/) using the sliders of the `joint_state_publisher`.
Therefore, some additional scripts are needed:
1. `JointStateManager.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
1. `JointStateSubscriber.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
1. `RosConnector.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
1. `JointStatePatcher.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/UrdfPatcher`)

Add these scripts to your scene:
* Create a new empty GameObject called 'ROSConector'.<br />
* Drag and drop the scripts `RosConnector.cs` and `JointStateSubscriber.cs` from the Project window to the Hierarchy window to the GameObject `ROSConnector`<br />
* Update the IP address for the ROS Bridge server.<br />
![GameObject ROSConnector](img/ROSConnector.PNG)<br />
* Drag and drop the script `JointStateManager.cs` from the Project window to the Hierarchy window to the GameObject of the robot [NextageOpen](http://nextage.kawada.jp/en/open/) imported above.
![JointStateManager](img/JointStateManager.PNG)<br />
* Create a new empty GameObject called 'Patchers'.<br />
* Drag and drop the script `JointStatePatcher.cs` from the Project window to the Hierarchy window to the GameObject `Patchers`<br />
* Drag and drop the robot you want to move from the Hierarchy window to the input `Urdf Model` in the Inspector Window of the GameObject `Patchers`<br />
* In the Inspector window of the GameObject `Patchers` click on `Apply JointStateManagers`. This enables the robot in [Unity3D](https://unity3d.com/) to move.
![Patchers](img/Patchers.PNG)<br />

Now all required scripts are included and the model is ready to move.

* When the `Play` button in pressed, the ROS terminal will show that a client has connected:
```
[INFO] [1503941527.383088]: Client connected.  1 clients total.
[INFO] [1503941527.598069]: [Client 1] Subscribed to /joint_states
```
* Now moving the sliders of the `joint_state_publisher` in  [ROS](http://www.ros.org/) moves the robot in [Unity3D](https://unity3d.com/)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
