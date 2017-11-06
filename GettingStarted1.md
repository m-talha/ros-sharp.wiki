# Getting Started 1: Import [URDF](http://wiki.ros.org/urdf) from a local directory to [Unity3D](https://unity3d.com/) Windows-only example using [ROS#](https://github.com/siemens/ros-sharp)

In this getting started tutorial we show you all the required steps to import [URDF](http://wiki.ros.org/urdf) from a local directory to [Unity3D](https://unity3d.com/) using [ROS#](https://github.com/siemens/ros-sharp).<br />
Therefor, we use a Windows computer, install [Unity3D](https://unity3d.com/) and set up an example [Unity3D](https://unity3d.com/) project to use [ROS#](https://github.com/siemens/ros-sharp).<br />
Finally, the [URDF](http://wiki.ros.org/urdf) of an example robot is imported for illustrative purposes.

## Installing and setting up [Unity3D](https://unity3d.com/)
### Installing [Unity3D](https://unity3d.com/)
 * [Download](https://store.unity.com/) and install [Unity3D](https://unity3d.com/)
 * Start [Unity3D](https://unity3d.com/) and sign in or create an account to check the licence (just follow the instructions on the screen)
 * Now [Unity3D](https://unity3d.com/) is ready to use<br />

### Setting up [Unity3D](https://unity3d.com/)
* Start [Unity3D](https://unity3d.com/) and create a new project
To keep the setup as simple as possible an [Unity3D](https://unity3d.com/) package including full functionality is provided. This can be easily loaded to your [Unity3D](https://unity3d.com/) project.
* Go to `Assets` > `Import Package` > `Custom Package...` and select `RosSharpGettingStartedTutorials.unitypackage` from [ros-sharp/Release](https://github.com/siemens/ros-sharp/tree/master/Release)
* Select all sources and press `Import`
* Select the `DefaultScene` by clicking on this file in `/PATH_TO_YOUR_UNITY_PROJECT/Assets/`

Now your setup is complete and [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) and [URDF#](https://github.com/siemens/ros-sharp/tree/master/UrdfImporter/UrdfSharp) are included in your [Unity3D](https://unity3d.com/) project.
Once the plugins have been loaded, the following new menu items will show up:
* `ROSBridgeClient` > `Import URDF Assets...`<br />
![ROSbridge in Unity](img/UnityROSbridge.png)<br />
* `GameObject` > `3D Object` > `URDF Model`<br />
![URDF# in Unity](img/UnityURDFModel.png)<br />
Furthermore various scripts and GameObjects are now contained in the `Assets` folder. These accomplish different functionalities explained in the different Getting Started tutorials.<br />
![Assets folder in Unity](img/UnityAssets.PNG)<br />

Now the [URDF](http://wiki.ros.org/urdf) of the robot is needed. The [URDF](http://wiki.ros.org/urdf) is usually contained in the `description` package of the robot.<br />
In this example the [NextageOpen](http://nextage.kawada.jp/en/open/) robot is used. The required [URDF](http://wiki.ros.org/urdf) file is already contained in `/PATH_TO_YOUR_UNITY_PROJECT/Assets/Urdf/NextageOpen`.

<blockquote>
<p><strong>Note:</strong>
Unfortunately the structure and location of the .urdf varies from robot to robot. To allow URDF# to find the .urdf it has to be located in this path:
/PATH_TO_YOUR_UNITY_PROJECT/Assets/Urdf/ROBOT_FOLDER
</blockquote>

## Importing [URDF](http://wiki.ros.org/urdf) to [Unity3D](https://unity3d.com/) from a local directory
Now lets test the functionality.
* In [Unity3D](https://unity3d.com/) go to `GameObject` > `3D Object` > `URDF Model` and select the [URDF](http://wiki.ros.org/urdf) file mentioned above. (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/Urdf/NextageOpen/robot_description.urdf`)
* A GameObject in the scene is created and displayed in [Unity3D](https://unity3d.com/).<br />
![Robot in Unity3D](img/RobotUnity2.PNG)

## Moving the robot in [Unity3D](https://unity3d.com/)
To move the imported robot, two additional scripts are required:
* `JointAxisInput.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `JointControl.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/UrdfPatcher/`)

These scripts can be used for every joint.
* Drag and drop the two scripts from the Project window to the Hierarchy window to the desired joint. (In this example the `HEAD_JOINT0_Link (revolute Joint: HEAD_JOINT0)` is used)
* The Inspector window of this joint looks like this:<br />
![Inspector window](img/InspectorWindow.PNG)
* Insert the `Lower Limit`, `Upper Limit` and `Step` f. e.:
 * `Lower Limit` `-90`
 * `Upper Limit` `90`
 * `Step` `1`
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
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
