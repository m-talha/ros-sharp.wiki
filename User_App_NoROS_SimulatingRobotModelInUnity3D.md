# 3.2 Simulating a robot model in [Unity](https://unity3d.com/)
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity on Windows](User_Inst_Unity3DOnWindows)
* [2.1 Importing URDF on Windows](User_App_NoROS_ImportingURDFOnWindows)

To move the imported robot, two additional scripts are required:
* `AxisInput.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `JointTransformManager.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/UrdfPatcher/`)

These scripts can be used for every joint.
* Drag and drop the two scripts from the Project window to the Hierarchy window to the desired joint. (In this example the `HEAD_JOINT0_Link (revolute Joint: HEAD_JOINT0)` is used)
* The Inspector window of this joint looks like this:<br />
![Inspector window](img/InspectorWindow.PNG)
* Insert the `Step` f. e.: `1`
* the `Angle Set Point` defines the angle the joint has to move to and can be set to any desired number
* the joint can also be controlled with a certain axis, defined in `Edit` > `Project Settings` > `Input`
 * `AxisInput` gives information about the active button of the axis
 * In the `AxisName` f.e. insert `Fire1`
 * Adapt the settings of `Fire1` like the following:<br />
 ![Input Manager](img/InputManager.PNG)<br />
 This allows you to move the joint by pressing `a` and `s`
* press play and `a` and `s` respectively to move the joint

It is possible to move more than one joint at a time. Therefor, drag and drop the two scripts to multiple joints and configure the desired input axis.<br />
![Moving Robot](img/MovingRobot.PNG)<br />

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
