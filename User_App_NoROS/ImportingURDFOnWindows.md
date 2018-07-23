# 3.1 Importing a URDF on Windows
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity on Windows](../User_Inst/Unity3DOnWindows)
* [1.6 Shadow Hand](../User_Inst/ShadowHand)
</br>

## Copy the Model data into the Unity Asset folder

### General Approach:
1. Copy the `urdf` file into an arbitrary Asset subfolder.
2. Copy all resources (mesh and texture files) into the same subfolder while maintaining the original folder structure of the ROS package.
3. In [Unity](https://unity3d.com/) click `GameObject` > `3D Object` > `URDF Model` and select the `.urdf` file.

### Shadow Hand Example:
1. Copy the `shadowhand.urdf` from `simox_ros/sr_grasp_description/urdf` to:
```
/Assets/Urdf/simox_ros/shadowhand.urdf
```
2. Copy the `.dae` mesh geometry files from `simox_ros/sr_grasp_description/meshes` to:
```
/Assets/Urdf/simox_ros/sr_grasp_description/simox_ros/sr_grasp_description/meshes
```
3. In [Unity](https://unity3d.com/) click `GameObject` > `3D Object` > `URDF Model` and select `shadowhand.urdf`.

Here is an illustration of the resulting [Shadow Hand](https://www.shadowrobot.com/products/dexterous-hand/) GameObject which is directly imported into the scene.

![Shadow Hand in Unity](../img/User_App_NoROS_ImportingURDFOnWindows_ShadowHand.PNG)

##### Next tutorial: [3.2 Simulating a robot model in Unity](SimulatingRobotModelInUnity3D)

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
