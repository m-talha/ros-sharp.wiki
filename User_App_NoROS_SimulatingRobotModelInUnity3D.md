# 3.2 Simulating a robot model in [Unity](https://unity3d.com/)
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity on Windows](User_Inst_Unity3DOnWindows)
* [3.1 Importing URDF on Windows](User_App_NoROS_ImportingURDFOnWindows)

In this example the physical simulation is done by using motors in [Unity](https://unity3d.com/).
Therefore, create a new GameObject `ShadowHandPatcher` and drag and drop the script `ShadowHandPatcher` to this GameObject and press `Apply`.

To move the imported robot by using the motor in [Unity](https://unity3d.com/), two additional scripts are required:
* `JoyAxisJointMotorWriter.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/MessageHandling/`)
* `DirectJoyAxisReceiver.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/MessageHandling/`)

These scripts can be used for every joint.
* Drag and drop the two scripts from the Project window to the Hierarchy window to the desired joint. (In this example the `ffmiddle (revolute Joint: FFJ2)`is used)
* In the `Joy Axis Joint Motor Writer (Script)` of this joint change `Max Velocity` to `100`
* Define the `Axis Name` of the `Direct Joy Axis Receiver (Script)` (f.e. to `Fire1`) to set the desired input controller
* In `Edit` > `Project Settings` > `Input` there is an overview of all input axes<br />
![Input Manager](img/User_App_NoROS_SimulatingRobotModelInUnity3D_InputManager.PNG)<br />
* After pressing play, pushing `a` and `s` respectively will move the joints <br />
![Moving Shadow Hand](img/User_App_NoROS_SimulatingRobotModelInUnity3D_ShadowHand.png)<br />

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
