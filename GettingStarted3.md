# Getting Started 3: [ROS#](https://github.com/siemens/ros-sharp) and [ROS](http://www.ros.org/) interaction to import [URDF](http://wiki.ros.org/urdf) and to move the robot using an Odometry Subscriber

In this getting started tutorial we show you how to move your [URDF](http://wiki.ros.org/urdf) model imported to [Unity3D](https://unity3d.com/) using [ROS](http://www.ros.org/) (in particular [Gazebo](http://gazebosim.org/))
Therefor, we use a Windows host machine, install [Unity3D](https://unity3d.com/) and [Oracle VM VirtualBox](https://www.virtualbox.org/) on it, set up Ubuntu on a virtual machine and install and set up the [ROS](http://www.ros.org/) environment and required packages.<br />
Finally, the [URDF](http://wiki.ros.org/urdf) of an example robot is imported and moved for illustrative purposes.

## Setting up Windows
### Installing and Setting up [Unity3D](https://unity3d.com/)
#### Installing [Unity3D](https://unity3d.com/)
* [Download](https://store.unity.com/) and install [Unity3D](https://unity3d.com/)
* Start [Unity3D](https://unity3d.com/) and sign in or create an account to check the licence (just follow the instructions on the screen)
* Now [Unity3D](https://unity3d.com/) is ready to use

#### Setting up [Unity3D](https://unity3d.com/)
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

### Installing and Setting up Ubuntu on [Oracle VM VirtualBox](https://www.virtualbox.org/)
* follow [this tutorial](https://linus.nci.nih.gov/bdge/installUbuntu.html)

#### Setting up the Ethernet Connection between Windows and Ubuntu on the VM:
As the [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) should run in [Unity3D](https://unity3d.com/) on Windows and the [ROSBridge Server](http://wiki.ros.org/rosbridge_server?distro=kinetic) should run on Ubuntu, the following network properties are needed, especially if the computer is behind a company proxy.

In the settings of the Ubuntu VM add two new network adapters.
 * Host-only Adapter<br />
 ![Host-only Adapter](img/HostOnly.PNG)<br />
 * Network Bridge<br />
 ![Bridged Adapter](img/BridgedAdapter.PNG)<br />
In both set the Promiscuous mode to `allow VMs` and set the `Cable Connected` tag.

In Ubuntu type `$ ifconfig` to check the network configuration and to verify your Ethernet connection to the Windows OS.
The IP address (`enp0s8`) of the Ubuntu system will be used by [rosbridge_suite](http://wiki.ros.org/rosbridge_suite?distro=kinetic) and [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) further below.

### Installing and Setting up [ROS](http://www.ros.org/) on the Ubuntu VM
* follow [this tutorial](http://wiki.ros.org/kinetic/Installation/Ubuntu) to install [ROS](http://www.ros.org/) Kinetic
* follow [this tutorial](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) to install and configure the  [ROS](http://www.ros.org/) environment

#### [ROS](http://www.ros.org/) setup hints
* Install `rosbridge-suite` via
```
sudo apt-get install ros-kinetic-rosbridge-server
```
See http://wiki.ros.org/rosbridge_suite for further info.
* Place the [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) package in the `src` folder of your catkin workspace
* Build by running `$ catkin_make` from the root folder of your catkin workspace

In order to import URDF from [ROS](http://www.ros.org/) to [Unity3D](https://unity3d.com/) a running ROS instance publishing the `.urdf` as `robot_description` parameter on the parameter server is required.

In this tutorial the robot [TurtleBot2](http://www.turtlebot.com/turtlebot2/) is used as an example.
*  Install the required [TurtleBot2](http://www.turtlebot.com/turtlebot2/) sources
```
$ sudo apt-get install ros-kinetic-turtlebot ros-kinetic-turtlebot-apps ros-kinetic-turtlebot-interactions ros-kinetic-turtlebot-simulator ros-kinetic-kobuki-ftd ros-kinetic-ar-track-alvar-msgs ros-kinetic-turtlebot-gazebo
```

In the simplest scenario the `.urdf` as `robot_description` parameter and the `robot/name` parameter have to be published to the parameter server and the `rosbridge_websocket` server and [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) are needed to set up the connection to Unity.
* This is accomplished by the `getting_started3.launch` file contained in `/PATH_TO_YOUR_CATKIN_WORKSPACE/src/file_server/launch`:

```
<launch>

	<param name="robot/name" value="Turtlebot2"/>

	<include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch">
		<param name="port" value="9090"/>
	</include>

	<node name="file_server" pkg="file_server" type="file_server" output="screen"/>

	<include file="$(find turtlebot_gazebo)/launch/turtlebot_world.launch">
	</include>

</launch>
```

Let us take a look at each line in detail.

```
<param name="robot/name" value="Turtlebot2"/>
```
...defines a parameter on the parameter server that specifies the name of the robot.
```
<include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch">
	<param name="port" value="9090"/>
</include>
```
...launches the `rosbridge_websocket` server on `http://${IP_ADDRESS_OF_ROS_MACHINE}:9090`.
```
<node name="file_server" pkg="file_server" type="file_server" output="screen"/>
```
...launches the [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) node that runs a service that accepts file name requests that start with `package://` and are of type `.dae`, and responds with the contents of the file. See the [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) repository for more details.
```
<include file="$(find turtlebot_gazebo)/launch/turtlebot_world.launch">
</include>
```
...includes the standard `.launch` file for simulating the [TurtleBot2](http://www.turtlebot.com/turtlebot2/) in [Gazebo](http://gazebosim.org/)

## Importing [URDF](http://wiki.ros.org/urdf) to [Unity3D](https://unity3d.com/) from [ROS](http://www.ros.org/)
Now lets test the functionality.
* in Ubuntu launch the `.launch` file explained above
```
$ roslaunch file_server getting_started3.launch
```
You should get an output similar to the following:

```
verena@verena-VirtualBox:~$ roslaunch file_server getting_started3.launch
... logging to /home/verena/.ros/log/629e914a-c31c-11e7-b9ef-080027a77078/roslaunch-verena-VirtualBox-360.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

WARN: unrecognized 'param' tag in <include> tag
xacro: Traditional processing is deprecated. Switch to --inorder processing!
To check for compatibility of your document, use option --check-order.
For more infos, see http://wiki.ros.org/xacro#Processing_Order
xacro.py is deprecated; please use xacro instead
started roslaunch server http://verena-VirtualBox:41127/

SUMMARY
========

PARAMETERS
 * /bumper2pointcloud/pointcloud_radius: 0.24
 * /cmd_vel_mux/yaml_cfg_file: /home/verena/catk...
 * /depthimage_to_laserscan/output_frame_id: /camera_depth_frame
 * /depthimage_to_laserscan/range_min: 0.45
 * /depthimage_to_laserscan/scan_height: 10
 * /robot/name: Turtlebot2
 * /robot_description: <?xml version="1....
 * /robot_state_publisher/publish_frequency: 30.0
 * /rosapi/params_glob: [*]
 * /rosapi/services_glob: [*]
 * /rosapi/topics_glob: [*]
 * /rosbridge_websocket/address:
 * /rosbridge_websocket/authenticate: False
 * /rosbridge_websocket/bson_only_mode: False
 * /rosbridge_websocket/delay_between_messages: 0
 * /rosbridge_websocket/fragment_timeout: 600
 * /rosbridge_websocket/max_message_size: None
 * /rosbridge_websocket/params_glob: [*]
 * /rosbridge_websocket/port: 9090
 * /rosbridge_websocket/retry_startup_delay: 5
 * /rosbridge_websocket/services_glob: [*]
 * /rosbridge_websocket/topics_glob: [*]
 * /rosdistro: kinetic
 * /rosversion: 1.12.7
 * /use_sim_time: True

NODES
  /
    bumper2pointcloud (nodelet/nodelet)
    cmd_vel_mux (nodelet/nodelet)
    depthimage_to_laserscan (nodelet/nodelet)
    file_server (file_server/file_server)
    gazebo (gazebo_ros/gzserver)
    gazebo_gui (gazebo_ros/gzclient)
    laserscan_nodelet_manager (nodelet/nodelet)
    mobile_base_nodelet_manager (nodelet/nodelet)
    robot_state_publisher (robot_state_publisher/robot_state_publisher)
    rosapi (rosapi/rosapi_node)
    rosbridge_websocket (rosbridge_server/rosbridge_websocket)
    spawn_turtlebot_model (gazebo_ros/spawn_model)

auto-starting new master
process[master]: started with pid [374]
ROS_MASTER_URI=http://localhost:11311

setting /run_id to 629e914a-c31c-11e7-b9ef-080027a77078
process[rosout-1]: started with pid [388]
started core service [/rosout]
process[rosbridge_websocket-2]: started with pid [399]
process[rosapi-3]: started with pid [405]
process[file_server-4]: started with pid [407]
process[gazebo-5]: started with pid [421]
[ INFO] [1509991235.519243519]: ROSbridge File Server initialized.
process[gazebo_gui-6]: started with pid [430]
process[spawn_turtlebot_model-7]: started with pid [435]
process[mobile_base_nodelet_manager-8]: started with pid [436]
process[cmd_vel_mux-9]: started with pid [437]
process[bumper2pointcloud-10]: started with pid [438]
process[robot_state_publisher-11]: started with pid [439]
process[laserscan_nodelet_manager-12]: started with pid [443]
process[depthimage_to_laserscan-13]: started with pid [461]
registered capabilities (classes):
 - rosbridge_library.capabilities.call_service.CallService
 - rosbridge_library.capabilities.advertise.Advertise
 - rosbridge_library.capabilities.publish.Publish
 - rosbridge_library.capabilities.subscribe.Subscribe
 - <class 'rosbridge_library.capabilities.defragmentation.Defragment'>
 - rosbridge_library.capabilities.advertise_service.AdvertiseService
 - rosbridge_library.capabilities.service_response.ServiceResponse
 - rosbridge_library.capabilities.unadvertise_service.UnadvertiseService
[ INFO] [1509991236.389417784]: Finished loading Gazebo ROS API Plugin.
[ INFO] [1509991236.391502181]: waitForService: Service [/gazebo/set_physics_properties] has not been advertised, waiting...
[INFO] [1509991236.473678, 0.000000]: Rosbridge WebSocket server started on port 9090
[ INFO] [1509991237.014188969, 0.030000000]: waitForService: Service [/gazebo/set_physics_properties] is now available.
[ INFO] [1509991238.553788894, 0.240000000]: Camera Plugin: Using the 'robotNamespace' param: '/'
[ INFO] [1509991238.559405777, 0.240000000]: Camera Plugin (ns = /)  <tf_prefix_>, set to ""
[ INFO] [1509991238.800624127, 0.240000000]: Starting plugin Kobuki(ns = //)
[ WARN] [1509991238.800793705, 0.240000000]: Kobuki(ns = //): missing <rosDebugLevel> default is na
[ INFO] [1509991238.804451855, 0.240000000]: Kobuki(ns = //): <tf_prefix> =
[ INFO] [1509991238.804660655, 0.240000000]: Will publish tf. [mobile_base]
[ INFO] [1509991238.805666538, 0.240000000]: Physics dynamic reconfigure ready.
[ INFO] [1509991238.808515252, 0.240000000]: Kobuki(ns = //): Advertise joint_states[joint_states]!
[ INFO] [1509991238.810379947, 0.240000000]: Kobuki(ns = //): Advertise Odometry[odom]!
[ INFO] [1509991238.829479147, 0.240000000]: Kobuki(ns = //): Try to subscribe to mobile_base/commands/motor_power!
[ INFO] [1509991238.857487735, 0.240000000]: Kobuki(ns = //): Try to subscribe to mobile_base/commands/reset_odometry!
[ INFO] [1509991238.877406012, 0.240000000]: Kobuki(ns = //): Try to subscribe to mobile_base/commands/velocity!
[ INFO] [1509991238.892887347, 0.240000000]: Kobuki(ns = //): Advertise Cliff[mobile_base/events/cliff]!
[ INFO] [1509991238.899881105, 0.240000000]: Kobuki(ns = //): Advertise Bumper[mobile_base/events/bumper]!
[ INFO] [1509991238.909494395, 0.240000000]: Kobuki(ns = //): Advertise IMU[mobile_base/sensors/imu_data]!
[ INFO] [1509991238.909594149, 0.240000000]: GazeboRosKobuki plugin ready to go! [mobile_base]
Unhandled exception in thread started by
sys.excepthook is missing
lost sys.stderr
[spawn_turtlebot_model-7] process has finished cleanly
log file: /home/verena/.ros/log/629e914a-c31c-11e7-b9ef-080027a77078/spawn_turtlebot_model-7*.log

```
* The [TurtleBot2](http://www.turtlebot.com/turtlebot2/) appears in its default world in [Gazebo](http://gazebosim.org/)
![Gazebo](img/Gazebo.PNG)<br />
* In [Unity3D](https://unity3d.com/) go to `RosBridgeClient` > `Import URDF Assets...` and a dialog box appears
* Change the address to the IP address of `enp0s8` mentioned earlier in this tutorial (in the section `Setting up the network`) and the port to `9090` as displayed in the `roslaunch` terminal. `ws://xxx.xxx.xxx.xxx:9090`<br />
![UrdfImporter](img/URDFImporter.PNG)<br />
* Clicking the button `Read Robot Description` initiates the import and leads to the following output in the `roslaunch` terminal

```
[INFO] [1509991286.918526, 48.150000]: Client connected.  1 clients total.
[ INFO] [1509991287.658494374, 48.890000000]: get_file request: package://kobuki_description/meshes/wheel.dae

[ INFO] [1509991287.928609984, 49.170000000]: get_file request: package://kobuki_description/meshes/main_body.dae

[ INFO] [1509991287.971556717, 49.210000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/pole_middle.dae

[ INFO] [1509991287.998222946, 49.240000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/plate_bottom.dae

[ INFO] [1509991288.000638151, 49.240000000]: get_file request: package://turtlebot_description/meshes/sensors/sensor_pole.dae

[ INFO] [1509991288.018768869, 49.260000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/pole_bottom.dae

[ INFO] [1509991288.172267700, 49.400000000]: get_file request: package://turtlebot_description/meshes/sensors/xtion_pro_camera.dae

[ INFO] [1509991288.189550094, 49.430000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/plate_middle.dae

[ INFO] [1509991288.205658288, 49.440000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/plate_top.dae

[ INFO] [1509991288.209820216, 49.450000000]: get_file request: package://turtlebot_description/meshes/sensors/xtion_pro_stack.dae

[ INFO] [1509991288.216192266, 49.460000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/pole_top.dae

[ INFO] [1509991288.231706455, 49.470000000]: get_file request: package://kobuki_description/meshes/images/wheel.jpg

[ INFO] [1509991288.256647588, 49.500000000]: get_file request: package://turtlebot_description/meshes/sensors/xtion_pro.jpg

[ INFO] [1509991288.280206425, 49.520000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/images/2f_pole.jpg

[ INFO] [1509991288.295392400, 49.540000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/images/1f_stack.jpg

[ INFO] [1509991288.318985729, 49.560000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/images/1f_pole.jpg

[ INFO] [1509991288.417193748, 49.660000000]: get_file request: package://kobuki_description/meshes/images/main_body.jpg

[ INFO] [1509991288.429943513, 49.670000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/images/2f_stack.jpg

[ INFO] [1509991288.454795475, 49.700000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/images/3f_pole.jpg

[ INFO] [1509991288.486100069, 49.720000000]: get_file request: package://turtlebot_description/meshes/stacks/hexagons/images/3f_stack.jpg

[ INFO] [1509991288.513492896, 49.750000000]: get_file request: package://turtlebot_description/meshes/sensors/xtion_pro_camera.jpg

[INFO] [1509991288.624819, 49.870000]: Client disconnected. 0 clients total.
```
* Another dialog box appears<br />
![URDF Assets imported](img/AssetsImported2.PNG)<br />
* Clicking `Yes` leads to a creation of a GameObject in the scene<br />
![Robot in Unity](img/RobotUnity3.PNG)<br />

## Moving the robot using [Gazebo](http://gazebosim.org/)
Now we want to move the robot in [Unity3D](https://unity3d.com/) using [Gazebo](http://gazebosim.org/).
Therefor, some additional scripts are needed:
* `OdometryTransformManager.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `OdometrySubscriber.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `RosConnector.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `OdometryPatcher.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/UrdfPatcher`)

* Drag and drop the scripts `RosConnector.cs` and `OdometrySubscriber.cs` from the Project window to the Hierarchy window to the GameObject `ROSConnector`<br />
![GameObject ROSConnector](img/ROSConnector2.PNG)<br />
* Drag and drop the script `OdometryTransformManager.cs` from the Project window to the Hierarchy window to the GameObject of the robot [TurtleBot2](http://www.turtlebot.com/turtlebot2/) imported above.
![OdometryTransformManager](img/OdometryTransformManager.PNG)<br />
* Drag and drop the script `OdometryPatcher.cs` from the Project window to the Hierarchy window to the GameObject `Patchers`<br />
* Drag and drop the robot you want to move from the Hierarchy window to the input `Urdf Model` in the Inspector Window of the GameObject `Patchers`<br />
![Patchers](img/Patchers2.PNG)<br />

Now all required scripts are included and the model is ready to move.

---

* When the `Play` button in pressed, the ROS terminal will show that a client has connected:
```
[INFO] [1509992186.325234, 946.910000]: Client connected.  1 clients total.
[INFO] [1509992186.567785, 947.160000]: [Client 1] Subscribed to /odom
```
* In the Inspector window of the GameObject `Patchers` click on `Apply OdometryManagers`. This enables the robot to move in [Unity3D](https://unity3d.com/).
* Now launch the teleoperation `.launch` file:
```
$ roslaunch turtlebot_teleop keyboard_teleop.launch
```
* Pressing the buttons described in the output of the teleoperation `launch` file will move the robot in [Unity3D](https://unity3d.com/).

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
