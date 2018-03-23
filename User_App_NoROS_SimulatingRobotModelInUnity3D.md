# 3.2 Simulating a robot model in [Unity](https://unity3d.com/)
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity on Windows](User_Inst_Unity3DOnWindows)
* [3.1 Importing URDF on Windows](User_App_NoROS_ImportingURDFOnWindows)

To move the imported robot by manipulating the joint transform, two additional scripts are required:
* `JoyAxisJointTransformWriter.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/MessageHandling/`)
* `DirectJoyAxisReceiver.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/MessageHandling/`)

These scripts can be used for every joint.
* Drag and drop the two scripts from the Project window to the Hierarchy window to the desired joint. (In this example the `ffmiddle (revolute Joint: FFJ2)`, `thdistal (revolute Joint: THJ1)` and `wrist (revolute Joint: WRJ2)` are used)
* In each of these joints tag `Do Apply Unity Joint Limits` and set the `Step Length` of the `Joy Axis Joint Transform Writer (Script)` for example as follows:
 * `ffmiddle (revolute Joint: FFJ2)`: `2`
 * `thdistal (revolute Joint: THJ1)`: `1`
 * `wrist (revolute Joint: WRJ2)`: `0.5`
* In each of these joints define the `Axis Name` of the `Direct Joy Axis Receiver (Script)` (f.e. to `Fire1`) to set the desired input controller
* In `Edit` > `Project Settings` > `Input` there is an overview of all input axes<br />
![Input Manager](img/User_App_NoROS_SimulatingRobotModelInUnity3D_InputManager.PNG)<br />
* After pressing play, pushing `a` and `s` respectively will move the joints <br />
![Moving Shadow Hand](img/User_App_NoROS_SimulatingRobotModelInUnity3D_MovingShadowHand.png)<br />

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
