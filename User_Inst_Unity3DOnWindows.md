# 1.1  [Unity](https://unity3d.com/) on Windows
## Installing [Unity](https://unity3d.com/)
 * [Download](https://store.unity.com/) and install [Unity](https://unity3d.com/)
 * Start [Unity](https://unity3d.com/) and sign in or create an account to check the license (just follow the instructions on the screen)
 * Now [Unity](https://unity3d.com/) is ready to use<br />

## Setting up [Unity](https://unity3d.com/)
* Start [Unity](https://unity3d.com/) and create a new project
To keep the setup as simple as possible an [Unity3D](https://unity3d.com/) package including full functionality is provided. This can be easily loaded to your [Unity](https://unity3d.com/) project.
* Go to `Assets` > `Import Package` > `Custom Package...` and select `RosSharp.unitypackage` from [ros-sharp/Release](https://github.com/siemens/ros-sharp/tree/master/Release)
* Select all sources and press `Import`
<!--* Select the `DefaultScene` by clicking on the respective file in `/PATH_TO_YOUR_UNITY_PROJECT/Assets/`-->

Now your setup is complete and [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) and [UrdfImporter](https://github.com/siemens/ros-sharp/tree/master/UrdfImporter) are included in your [Unity](https://unity3d.com/) project.
Once the plugins have been loaded, the following new menu items will show up:
* `ROSBridgeClient` > `Import URDF Assets...`<br />
![ROSbridge in Unity](img/UnityROSbridge.png)<br />
* `GameObject` > `3D Object` > `URDF Model`<br />
![URDF# in Unity](img/UnityURDFModel.png)<br />
Furthermore various scripts and GameObjects are now contained in the `Assets` folder. These accomplish different functionalities explained in the tutorials of section [2](User_App_NoROS_ApplicationExamplesWithoutROSConnection) and [3](User_App_ROS_ApplicationExamplesWithROSConnection) .<br />
![Assets folder in Unity](img/UnityAssets.PNG)<br />

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
