# Getting Started 2: [ROS#](https://github.com/siemens/ros-sharp) and [ROS](http://www.ros.org/) interaction to import [URDF](http://wiki.ros.org/urdf) and to move the robot using a Joint State Subscriber

In this getting started tutorial we show you all the required steps to set up your environment to use [ROS#](https://github.com/siemens/ros-sharp) with [ROS](http://www.ros.org/) to import [URDF](http://wiki.ros.org/urdf) into a [Unity3D](https://unity3d.com/) project.<br />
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

In this tutorial the robot [NextageOpen](http://nextage.kawada.jp/en/open/) is used as an example.
*  Clone the `rtmros_nextage` repository into the `src` folder of your catkin workspace to get the [NextageOpen](http://nextage.kawada.jp/en/open/) sources
```
git clone https://github.com/tork-a/rtmros_nextage
```

In the folder `rtmros_nextage/nextage_description/urdf` you can find the `.urdf` file of the robot `NextageOpen.urdf`. Furthermore, the meshes are contained in the folder `rtmros_nextage/nextage_description/urdf/meshes` .

In the simplest scenario the `.urdf` as `robot_description` parameter and the `robot/name` parameter have to be published to the parameter server and the `rosbridge_websocket` server and [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) are needed to set up the connection to Unity.
* This is accomplished by the `getting_started2.launch` file contained in `/PATH_TO_YOUR_CATKIN_WORKSPACE/src/file_server/launch`:
```
<launch>
	<arg name="gui" default="true"/>

	<param name="robot/name" value="NextageOpen"/>
	<param name="robot_description" textfile="$(find nextage_description)/urdf/NextageOpen.urdf"/>
	<param name="use_gui" value="$(arg gui)"/>

	<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher"/>
	<node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>

	<include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch">
		<param name="port" value="9090"/>
	</include>

	<node name="file_server" pkg="file_server" type="file_server" output="screen"/>
</launch>
```
Let us take a look at each line in detail.

```
<arg name="gui" default="true"/>
```
...defines an argument that controls whether or not the `joint-state-controller` displays a GUI that consists of sliders to specify the position of each joint.
```
<param name="robot/name" value="NextageOpen"/>
```
...defines a parameter on the parameter server that specifies the name of the robot.
```
<param name="robot_description" textfile="$(find nextage_description)/urdf/NextageOpen.urdf"/>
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
...launches the [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) node that runs a service that accepts file name requests that start with `package://` and are of type `.dae`, and responds with the contents of the file. See the [file_server](https://github.com/siemens/ros-sharp/tree/master/file_server) repository for more details.

## Importing [URDF](http://wiki.ros.org/urdf) to [Unity3D](https://unity3d.com/) from [ROS](http://www.ros.org/)
Now lets test the functionality.
* in Ubuntu launch the `.launch` file explained above
```
$ roslaunch file_server getting_started2.launch
```
You should get an output similar to the following:

```
verena@verena-VirtualBox:~$ roslaunch file_server getting_started2.launch
... logging to /home/verena/.ros/log/2ff20c20-a375-11e7-9590-080027a77078/roslaunch-verena-VirtualBox-4869.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

WARN: unrecognized 'param' tag in <include> tag
started roslaunch server http://verena-VirtualBox:38515/

SUMMARY
========

PARAMETERS
 * /robot/name: NextageOpen
 * /robot_description: <?xml version="1....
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
 * /use_gui: True

NODES
  /
    file_server (file_server/file_server)
    joint_state_publisher (joint_state_publisher/joint_state_publisher)
    robot_state_publisher (robot_state_publisher/state_publisher)
    rosapi (rosapi/rosapi_node)
    rosbridge_websocket (rosbridge_server/rosbridge_websocket)

auto-starting new master
process[master]: started with pid [4880]
ROS_MASTER_URI=http://localhost:11311

setting /run_id to 2ff20c20-a375-11e7-9590-080027a77078
process[rosout-1]: started with pid [4893]
started core service [/rosout]
process[joint_state_publisher-2]: started with pid [4907]
process[robot_state_publisher-3]: started with pid [4911]
process[rosbridge_websocket-4]: started with pid [4912]
process[rosapi-5]: started with pid [4913]
process[file_server-6]: started with pid [4926]
[ INFO] [1506510937.914012918]: ROSbridge File Server initialized.
registered capabilities (classes):
 - rosbridge_library.capabilities.call_service.CallService
 - rosbridge_library.capabilities.advertise.Advertise
 - rosbridge_library.capabilities.publish.Publish
 - rosbridge_library.capabilities.subscribe.Subscribe
 - <class 'rosbridge_library.capabilities.defragmentation.Defragment'>
 - rosbridge_library.capabilities.advertise_service.AdvertiseService
 - rosbridge_library.capabilities.service_response.ServiceResponse
 - rosbridge_library.capabilities.unadvertise_service.UnadvertiseService
[INFO] [1506510938.594029]: Rosbridge WebSocket server started on port 9090

```

Furthermore the `joint-state-controller` GUI containing sliders for each joint appears.<br />
![roslaunch urdf_exporter](img/joint_state_controller.PNG)<br />
* In [Unity3D](https://unity3d.com/) go to `RosBridgeClient` > `Import URDF Assets...` and a dialog box appears
* Change the address to the IP address of `enp0s8` mentioned earlier in this tutorial (in the section `Setting up the network`) and the port to `9090` as displayed in the `roslaunch` terminal. `ws://xxx.xxx.xxx.xxx:9090`<br />
![UrdfImporter](img/URDFImporter.PNG)<br />
* Clicking the button `Read Robot Description` initiates the import and leads to the following output in the `roslaunch` terminal

```
[INFO] [1506521486.765721]: Client connected.  1 clients total.
[ INFO] [1506521487.280922397]: get_file request: package://nextage_description/urdf/meshes/WAIST_Link_mesh.dae

[ INFO] [1506521487.295677464]: get_file request: package://nextage_description/urdf/meshes/HEAD_JOINT0_Link_mesh.dae

[ INFO] [1506521487.305122765]: get_file request: package://nextage_description/urdf/meshes/LARM_JOINT0_Link_mesh.dae

[ INFO] [1506521487.320837900]: get_file request: package://nextage_description/urdf/meshes/LARM_JOINT2_Link_mesh.dae

[ INFO] [1506521487.351612098]: get_file request: package://nextage_description/urdf/meshes/HEAD_JOINT1_Link_mesh.dae

[ INFO] [1506521487.402341055]: get_file request: package://nextage_description/urdf/meshes/LARM_JOINT1_Link_mesh.dae

[ INFO] [1506521487.479292038]: get_file request: package://nextage_description/urdf/meshes/CHEST_JOINT0_Link_mesh.dae

[ INFO] [1506521487.500258423]: get_file request: package://nextage_description/urdf/meshes/LARM_JOINT3_Link_mesh.dae

[ INFO] [1506521487.511352820]: get_file request: package://nextage_description/urdf/meshes/LARM_JOINT4_Link_mesh.dae

[ INFO] [1506521487.520796502]: get_file request: package://nextage_description/urdf/meshes/RARM_JOINT0_Link_mesh.dae

[ INFO] [1506521487.570438162]: get_file request: package://nextage_description/urdf/meshes/LARM_JOINT5_Link_mesh.dae

[ INFO] [1506521487.578193911]: get_file request: package://nextage_description/urdf/meshes/RARM_JOINT2_Link_mesh.dae

[ INFO] [1506521487.625435031]: get_file request: package://nextage_description/urdf/meshes/RARM_JOINT1_Link_mesh.dae

[ INFO] [1506521487.647107521]: get_file request: package://nextage_description/urdf/meshes/RARM_JOINT3_Link_mesh.dae

[ INFO] [1506521487.658193576]: get_file request: package://nextage_description/urdf/meshes/RARM_JOINT4_Link_mesh.dae

[ INF
O] [1506521487.705067591]: get_file request: package://nextage_description/urdf/meshes/RARM_JOINT5_Link_mesh.dae
```
* Another dialog box appears<br />
![URDF Assets imported](img/URDFAssetsImported.PNG)<br />
* Clicking `Yes` leads to a creation of a GameObject in the scene<br />
![Robot in Unity](img/RobotUnity.PNG)<br />

## Moving the robot using [ROS](http://www.ros.org/) `joint_state_publisher`
Now we want to move the robot in [Unity3D](https://unity3d.com/) using the sliders of the `joint_state_publisher`.
Therefor, some additional scripts are needed:
* `JointStateManager.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `JointStateSubscriber.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `RosConnector.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `JointStatePatcher.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/UrdfPatcher`)

* Drag and drop the scripts `RosConnector.cs` and `JointStateSubscriber.cs` from the Project window to the Hierarchy window to the GameObject `ROSConnector`<br />
![GameObject ROSConnector](img/ROSConnector.PNG)<br />
* Drag and drop the script `JointStateManager.cs` from the Project window to the Hierarchy window to the GameObject of the robot [NextageOpen](http://nextage.kawada.jp/en/open/) imported above.
![JointStateManager](img/JointStateManager.PNG)<br />
* Drag and drop the script `JointStatePatcher.cs` from the Project window to the Hierarchy window to the GameObject `Patchers`<br />
* Drag and drop the robot you want to move from the Hierarchy window to the input `Urdf Model` in the Inspector Window of the GameObject `Patchers`<br />
![JointStateManager](img/Patchers.PNG)<br />

Now all required scripts are included and the model is ready to move.

---

* When the `Play` button in pressed, the ROS terminal will show that a client has connected:
```
[INFO] [1503941527.383088]: Client connected.  1 clients total.
[INFO] [1503941527.598069]: [Client 1] Subscribed to /joint_states
```
* In the Inspector window of the GameObject `Patchers` click on `Apply JointStateManagers`. This enables the robot in [Unity3D](https://unity3d.com/) to move.
* Now moving the sliders of the `joint_state_publisher` in  [ROS](http://www.ros.org/) moves the robot in [Unity3D](https://unity3d.com/)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
