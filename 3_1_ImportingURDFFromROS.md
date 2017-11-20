# 3.1 Importing a URDF from ROS
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity3D on Windows](1_1_Unity3DOnWindows.md)
* [1.3 ROS on Ubuntu](1_3_ROSOnUbuntu.md)
* [1.4 Robot configuration](1_4_1_NextageOpen.md)

* in Ubuntu launch the `gettingstarted2.launch` file explained earlier in [this tutorial](1_4_1_NextageOpen.md).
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

* In [Unity3D](https://unity3d.com/) go to `RosBridgeClient` > `Import URDF Assets...` and a dialog box appears
* Change the address to the IP address of `enp0s8` mentioned earlier in [this tutorial](1_2_UbuntuOnOracleVM.md) and the port to `9090` as displayed in the `roslaunch` terminal. `ws://xxx.xxx.xxx.xxx:9090`<br />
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

[&leftarrow; Previous Tutorial: 3. Application examples with ROS connection](3_ApplicationExamplesWithROSConnection.md)<br />
[&rightarrow; Next Tutorial: 3.2 Animating a robot model in Unity3D via ROS](3_2_AnimatingRobotModelInUnityViaROS.md)<br />
[:house:](Home.md)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
