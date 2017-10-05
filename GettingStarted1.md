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
 * If not present already, create the following folders in the `/PATH_TO_YOUR_UNITY_PROJECT/Assets` folder and include the following files or DLLs:
  * In the folder `Assets/Plugins`:
    * `RosBridgeClient.dll` from [ros-sharp/DLLs](https://github.com/siemens/ros-sharp/blob/master/DLLs/RosBridgeClient.dll)
    * `Newtonsoft.Json.dll` [Download here](http://www.newtonsoft.com/json)
    * `websocket-sharp.dll` [Download here](https://github.com/sta/websocket-sharp)
  * In the folder `Assets/Urdf/URDFImporter`: all from [ros-sharp/URDFsharp/URDFImporter](https://github.com/siemens/ros-sharp/tree/master/URDFsharp/URDFImporter)
    * `JointStateManager.cs`
    * `JointStatePatcher.cs`
    * `JointStateSubscriber.cs`
    * `KinematicPatcher.cs`
    * `RosConnector.cs`
    * `SpotLightManager.cs`
    * `SpotLightPatcher.cs`
    * `StringExtensions.cs`
    * `TransformExtensions.cs`
    * `Urdf.cs`
    * `XAttributeExtensions.cs`
  * In the folder `Assets/Urdf/URDFImporterEditor`: all from [ros-sharp/URDFsharp/URDFImporterEditor](https://github.com/siemens/ros-sharp/tree/master/URDFsharp/URDFImporterEditor)
    * `ExportUrdfAssetPackage.cs`
    * `UrdfGeneratorEditorWindow.cs`
    * `UrdfImporterEditorWindow.cs`
    * `UrdfMeshImporter.cs`

 Now your setup is complete and [ROSBridgeClient](https://github.com/siemens/ros-sharp/tree/master/ROSbridgeClient) and [URDF#](https://github.com/siemens/ros-sharp/tree/master/URDFsharp) are included in your [Unity3D](https://unity3d.com/) project.
 Once the plugins have been loaded, the following new menu items will show up:
 * `ROSbridge > Export URDF Unity Asset Package`
 * `ROSbridge > Import URDF Assets...`<br />
 ![ROSbridge in Unity](img/UnityROSbridge.png)<br />
 * `GameObject > 3D Object > URDF Model`<br />
 ![URDF# in Unity](img/UnityURDFModel.png)<br />

Now the [URDF](http://wiki.ros.org/urdf) of the robot is needed. The [URDF](http://wiki.ros.org/urdf) is usually contained in the `description` package of the robot.<br />
In this example the [NextageOpen](http://nextage.kawada.jp/en/open/) robot is used.
* Go to the folder `/PATH_TO_YOUR_UNITY_PROJECT/Assets/Urdf`
* clone the `rtmros_nextage` git repository to get the [NextageOpen](http://nextage.kawada.jp/en/open/) sources
```
git clone https://github.com/tork-a/rtmros_nextage
```
<blockquote>
<p><strong>Note:</strong>
In principle, any robot can be used, but only .dae mesh files are supported currently. Other formats (such as .stl) will be supported in the future.
</blockquote>
<blockquote>
<p><strong>Note:</strong>
Unfortunately the structure and location of the .urdf varies from robot to robot. To allow URDF# to find the .urdf it has to be located in this path:
/PATH_TO_YOUR_UNITY_PROJECT/Assets/Urdf/ROBOT_FOLDER
</blockquote>

When taking the [NextageOpen](http://nextage.kawada.jp/en/open/) robot as an example, it can be seen that the [URDF](http://wiki.ros.org/urdf) (`NextageOpen.urdf`) is located in:<br /> `/PATH_TO_YOUR_UNITY_PROJECT/Assets/Urdf/rtmros_nextage/nextage_description/urdf`<br />
Consequently, this [URDF](http://wiki.ros.org/urdf) has to be cut and inserted to this folder<br />
`/PATH_TO_YOUR_UNITY_PROJECT/Assets/Urdf/rtmros_nextage`<br />
Otherwise, [URDF#](https://github.com/siemens/ros-sharp/tree/master/URDFsharp) won't find the [URDF](http://wiki.ros.org/urdf), won't be able to import the [URDF](http://wiki.ros.org/urdf) to [Unity3D](https://unity3d.com/) and there will be errors.

## Importing [URDF](http://wiki.ros.org/urdf) to [Unity3D](https://unity3d.com/) from a local directory
Now lets test the functionality.
* In [Unity3D](https://unity3d.com/) go to `GameObject` > `3D Object` > `URDF Model` and select the [URDF](http://wiki.ros.org/urdf) file from the folder mentioned above. (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/Urdf/rtmros_nextage`)
* A GameObject in the scene is created and displayed in [Unity3D](https://unity3d.com/).<br />
![Robot in Unity3D](img/RobotUnity2.PNG)

## Moving the robot in [Unity3D](https://unity3d.com/)
To move the imported robot, two additional scripts (from [here](https://github.com/siemens/ros-sharp/tree/master/Example)) are required.
Add the following scripts to your `Assets/Scripts` folder:
* `JointAxisInput.cs`
* `JointControl.cs`

These scripts can be used for every joint.
* Drag and drop the two scripts from the Project window to the Hierarchy window to the desired joint (in this example the `HEAD_JOINT0_Link (revolute Joint: HEAD_JOINT0)` is used)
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
Author: Dr. Martin Bischoff (martin.bischoff@siemens.com)
