# 1.1  [Unity3D](https://unity3d.com/) on Windows
## Installing [Unity3D](https://unity3d.com/)
 * [Download](https://store.unity.com/) and install [Unity3D](https://unity3d.com/)
 * Start [Unity3D](https://unity3d.com/) and sign in or create an account to check the licence (just follow the instructions on the screen)
 * Now [Unity3D](https://unity3d.com/) is ready to use<br />

## Setting up [Unity3D](https://unity3d.com/)
* Start [Unity3D](https://unity3d.com/) and create a new project
To keep the setup as simple as possible an [Unity3D](https://unity3d.com/) package including full functionality is provided. This can be easily loaded to your [Unity3D](https://unity3d.com/) project.
* Go to `Assets` > `Import Package` > `Custom Package...` and select `RosSharpGettingStartedTutorials.unitypackage` from [ros-sharp/Release](https://github.com/siemens/ros-sharp/tree/master/Release)
* Select all sources and press `Import`
* Select the `DefaultScene` by clicking on the respective file in `/PATH_TO_YOUR_UNITY_PROJECT/Assets/`

Now your setup is complete and [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) and [URDF#](https://github.com/siemens/ros-sharp/tree/master/UrdfImporter/UrdfSharp) are included in your [Unity3D](https://unity3d.com/) project.
Once the plugins have been loaded, the following new menu items will show up:
* `ROSBridgeClient` > `Import URDF Assets...`<br />
![ROSbridge in Unity](img/UnityROSbridge.png)<br />
* `GameObject` > `3D Object` > `URDF Model`<br />
![URDF# in Unity](img/UnityURDFModel.png)<br />
Furthermore various scripts and GameObjects are now contained in the `Assets` folder. These accomplish different functionalities explained in the tutorials of section [2](2_ApplicationExamplesWithoutROSConnection.md) and [3](3_ApplicationExamplesWithROSConnection.md) .<br />
![Assets folder in Unity](img/UnityAssets.PNG)<br />

[&leftarrow; Previous Tutorial: 1. Installation and Configuration](1_InstallationAndConfiguration.md)<br />
[&rightarrow; Next Tutorial: 1.2 Ubuntu on Oracle VM](1_2_UbuntuOnOracleVM.md)<br />
[:house:](Home.md)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
