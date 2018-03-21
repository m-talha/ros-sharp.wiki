# 1.2 Ubuntu on [Oracle VM VirtualBox](https://www.virtualbox.org/)
* Follow [this tutorial](https://linus.nci.nih.gov/bdge/installUbuntu.html)

## Setting up the Network
As the [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) should run in [Unity](https://unity3d.com/) on Windows and the [ROSBridge Server](http://wiki.ros.org/rosbridge_server?distro=kinetic) should run on Ubuntu, the following network properties are needed, especially if the computer is behind a company proxy.

In the settings of the Ubuntu VM add two new network adapters.
 * Host-only Adapter<br />
 ![Host-only Adapter](img/User_Inst_UbuntuOnOracleVM_HostOnlyAdapter.PNG)<br />
 * Network Bridge<br />
 ![Bridged Adapter](img/User_Inst_UbuntuOnOracleVM_BridgedAdapter.PNG)<br />
In both set the Promiscuous mode to `allow VMs` and set the `Cable Connected` tag.

In Ubuntu type `$ ifconfig` to check the network configuration and to verify your Ethernet connection to the Windows OS.
The IP address (`enp0s8`) of the Ubuntu system will be used by [`rosbridge_suite`](http://wiki.ros.org/rosbridge_suite?distro=kinetic) and [RosBridgeClient](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) as mentioned later in [this tutorial](User_App_ROS_ImportingURDFFromROS).

----
© Siemens AG, 2017-2018
Author: Verena Röhrl
(verena.roehrl@siemens.com)
