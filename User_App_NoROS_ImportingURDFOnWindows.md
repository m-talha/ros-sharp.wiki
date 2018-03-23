# 3.1 Importing a URDF on Windows
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity on Windows](User_Inst_Unity3DOnWindows)
* [1.6 Shadow Hand](User_Inst_ShadowHand)
</br>

* Place the robot sources in the `Assets/Urdf` folder and make sure that you have this folder structure:<br />
```
/Assets
  /Urdf
    /robot_dir
      /robot_description
      robot.urdf
```
* Hence, for the example of the [Shadow Hand](https://www.shadowrobot.com/products/dexterous-hand/) the URDF file `shadowhand.urdf`, that can be found in `simox_ros/sr_grasp_description/urdf`, has to be moved, so that we have the folder structure above
* In [Unity](https://unity3d.com/) go to `GameObject` > `3D Object` > `URDF Model` and select the [URDF](http://wiki.ros.org/urdf) from your local directory. (Here select `Assets/Urdf/simox_ros/shadowhand.urdf`)
* A GameObject is created and displayed in the [Unity](https://unity3d.com/) scene.<br />

![Shadow Hand in Unity](img/User_App_NoROS_ImportingURDFOnWindows_ShadowHand.PNG)

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
