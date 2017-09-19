# Using [ROS#](https://github.com/siemens/ros-sharp) to import URDF from ROS into Unity

In this tutorial we will start with an empty Unity project and walk through the setup required to enable `ROS#` to import URDFs from:
- a local directory containing the `.urdf` file and the associated mesh files (`.dae`)
- a running ROS instance publishing the `.urdf` as `robot_description` parameter on the parameter server.

## Initial Setup
1. Include external dependencies.
 * In the Visual Studio Solution Explorer URDFImporter -> right click on References -> Add Reference
 * Browse to Unity DLLs (`C:\Program Files\Unity\Editor\Data\Managed`)
 * Select `UnityEditor.dll` and `UnityEngine.dll`
2. Compile the projects `ROSbridgeClient` and `URDFsharp`.
3. Open an empty Unity project. Note: An existing Unity project will also work; we use an empty project only for illustrative purposes.
4. If not present already, create the following folders in the `Assets` folder and include the following DLLs:
  * In the folder `Assets/Plugins`:
  	* `URDFImporter.dll` (from `URDFsharp/URDFImporter/bin/Debug`)
  * In the folder `Assets/Editor/Plugins`:
  	* `ROSbridgeClient.dll` (from `ROSbridgeClient/bin/Debug`)
  	* `Newtonsoft.Json.dll` (from `ROSbridgeClient/bin/Debug`)
  	* `websocket-sharp.dll` (from `ROSbridgeClient/bin/Debug`)
  	* `URDFImporterEditor.dll` (from `URDFsharp/URDFImporterEditor/bin/Debug`)

That completes the setup. Once the plugins have been loaded the following new menu items will show up:
  * `Rosbridge > Export URDF Unity Asset Package`
  * `Rosbridge > Import URDF Assets`
  * `GameObject > 3D Object > URDF Model`

## Use Case 1: Importing URDF from a local directory
1. Make sure the local directory containing the URDF and the required meshes follows the same folder structure as specified by the URDF.
<blockquote>
<p><strong>Note:</strong>
At present only pure `.urdf` files are supported and `.xacro` files are not supported (support will be added later).
</blockquote>

2. From the Unity editor menu select `GameObject > 3D Object > URDF Model` which will bring up a dialog box to select the required `.urdf` file. Once selected, click `Open` and the URDF model will be imported as a `GameObject` in the Unity Scene with name as specified by the `robot/name` parameter in the URDF.
<blockquote>
<p><strong>Note:</strong>
Only `.dae` mesh files are supported currently. Other formats (such as `.stl`) will be supported in the future.
</blockquote>

This operation only loads the robot as a GameObject with `Hinge Joints` specified for all joints of type `continuous` or `revolute` as specified in the URDF. There is no dependency on ROS at this point.

## Use Case 2: Importing URDF from running ROS instance
#### (RViz-like functionality with Joint State Control)
In this case we have a ROS instance running either locally or on a separate machine on the same network where the `robot_description` parameter carries the URDF of the robot.

### ROS setup hints

1. Clone the `rosbridge-suite` into the `src` folder of your `catkin` worksapce:
```
git clone https://github.com/RobotWebTools/rosbridge_suite.git
```
2. Place the `file_server` package in the `src` folder of your `catkin` workspace
3. Build by running `catkin_make` from the root folder of your `catkin` workspace
4. The following is an example `.launch` file for the simplest running scenario:

```
<launch>
	<arg name="gui" default="true"/>

	<param name="robot/name" value="huboplus"/>
	<param name="robot_description" textfile="$(find hubo_description)/urdf/huboplus.urdf"/>
	<param name="use_gui" value="$(arg gui)"/>

	<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher"/>
	<node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>

	<include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch">
		<param name="port" value="9090"/>
	</include>

	<node name="file_server" pkg="file_server" type="file_server" output="screen"/>
</launch>
```
Let us look at each line in detail.

```
<arg name="gui" default="true"/>
```
...defines an argument that controls whether or not the `joint-state-controller` displays a GUI that consists of sliders to specify the position of each joint.
```
<param name="robot/name" value="huboplus"/>
```
...defines a parameter on the parameter server that specifies the name of the robot.
```
<param name="robot_description" textfile="$(find hubo_description)/urdf/huboplus.urdf"/>
```
...makes the URDF of the robot available on the parameter server.
```
<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher"/>
<node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>
```
...publishes the joint states of the robot on the `/joint_states` topic.
```
<include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch">
	<param name="port" value="9090"/>
</include>
```
...launches the `rosbridge_websocket` server on `http://${IP_ADDRESS_OF_ROS_MACHINE}:9090`.
```
<node name="file_server" pkg="file_server" type="file_server" output="screen"/>
```
...launches the `file_server` node that runs a service that accepts file name requests that start with `package://` and are of type `.dae`, and responds with the contents of the file. See the `file_server` repository for more details.

### Unity Editor
1. From the Unity Editor Menu choose `RosBridge > Import URDF Assets` which brings up a dialog box:  
![urdfimporter_1](/uploads/89b0674e566ee8ed9aa737f162c5d67e/urdfimporter_1.PNG)
2. In the `Address` text box, enter the IP address and port of the `rosbridge_websocket`, i.e. `ws://xxx.xxx.xx.xx:9090` as displayed in the ROS terminal.
3. Click the button `Read Robot Description` and wait till another dialog box appears:
![urdfimporter_2](/uploads/6410af84263e767547401ca81c582fca/urdfimporter_2.PNG)
4. Click `Yes` and a GameObject is created in the scene with all the Joints mapped to the joints in the URDF as published in the `/joint_states` topic.
![Capture](/uploads/852d88f0cdf3c041879d1d7d5220ff54/Capture.PNG)
5. When the `Play` button is pressed, the ROS terminal will show that a client has connected:

```
[INFO] [1503941527.383088]: Client connected.  1 clients total.
[INFO] [1503941527.598069]: [Client 1] Subscribed to /joint_states
```
and moving the sliders will move the robot in Unity.
