# 1.2 Ubuntu on [Oracle VM VirtualBox](https://www.virtualbox.org/)
* follow [this tutorial](https://linus.nci.nih.gov/bdge/installUbuntu.html)

## Setting up the Ethernet Connection between Windows and Ubuntu on the VM:
As the [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) should run in [Unity3D](https://unity3d.com/) on Windows and the [ROSBridge Server](http://wiki.ros.org/rosbridge_server?distro=kinetic) should run on Ubuntu, the following network properties are needed, especially if the computer is behind a company proxy.

In the settings of the Ubuntu VM add two new network adapters.
 * Host-only Adapter<br />
 ![Host-only Adapter](img/HostOnly.PNG)<br />
 * Network Bridge<br />
 ![Bridged Adapter](img/BridgedAdapter.PNG)<br />
In both set the Promiscuous mode to `allow VMs` and set the `Cable Connected` tag.

In Ubuntu type `$ ifconfig` to check the network configuration and to verify your Ethernet connection to the Windows OS.
The IP address (`enp0s8`) of the Ubuntu system will be used by [rosbridge_suite](http://wiki.ros.org/rosbridge_suite?distro=kinetic) and [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) as mentioned later in [this tutorial](3_1_ImportingURDFFromROS.md).

[&leftarrow; Previous Tutorial: 1.1 Unity3D on Windows](1_1_Unity3DOnWindows.md)<br />
[&rightarrow; Next Tutorial: 1.3 ROS on Ubuntu](1_3_ROSOnUbuntu.md)<br />
[:house:](Home.md)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
