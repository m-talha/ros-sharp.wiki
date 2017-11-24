# Class Naming Guidelines for ROS# Classes in Unity3D #

**Typical Subscription:**

<img src="img/Subscription.png" width="640" alt ="Subscription"/>

**Typical Publication:**

<img src="img/Publication.png" width="640" alt ="Publication"/>

* Processor is optional and suggested for complex calculations and data conversions.

## Subscriber ##
* **Description:** A subscriber class subscribes to a ROS topic at runtime and
    * either provides the data to the Scene,
    * or calls a processor / manager to proceed with the message data.
* **Location:** in that GameObject which contains the corresponding [RosConnector](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/RosConnector.cs "")
* **Example:** [JointStateSubscriber](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/JointStateSubscriber.cs "")
subscribing `/joint_states` topic, calling all [JointStateManager](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/JointStateManager.cs "") in the Scene.

## Publisher ##
* **Description:** A publisher class publishes a ROS topic at runtime and
    * either collects the message data in the scene,
    * provides a method that is called by processors / managers.
* **Location:** in that GameObject which contains the corresponding [RosConnector](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/RosConnector.cs "")

## Manager ##

* **Description:** A manager class provides a certain functionality to a particular type of Unity3D GameObjects.
* **Location:** In that GameObject where it operates on.
* **Example:** [JointTransformManager](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/JointTransformManager.cs "") operates on HingeJoints, provides a method to set its angle.

## Processor ##
* **Description:** A processor class  processes data and/or performs calculations to make ROS data usable in Unity3D and vice versa. Processor classes are optional. They are used to keep Managers, Subscribers and Publishers small and flexible.
* **Location:** optional, preferably close to the componante which provides or recieves the data.

## Patcher ##
* **Description:** 
Typically an imported URDF model needs some application-specific adjustments in Unity3D.
A Patcher class applies these modifications to the URDF GameObject. Ideally, all adjustements in GameObjects created via an UrdfImport are realized by a combination of simple patchers, such that an updated URDF model can be re-imported and adjusted easily at a later point of time.
* **Location:**  in a particular patcher GameObject outside the URDF model
* **Example:** All Patchers are located [in the UrdfPatcher folder](https://github.com/siemens/ros-sharp/tree/master/Unity3D/Assets/RosSharp/Editor/UrdfPatcher).
 
[:house:](Home)

----
� Siemens AG, 2017
Author: Dr. Martin Bischoff (martin.bischoff@siemens.com)
