# 3.3 Importing a map from [ROS](http://www.ros.org/) using `/map`
**Note:** This tutorial assumes that you have completed the previous tutorials:
* [1.1 Unity3D on Windows](1_1_Unity3DOnWindows)
* [1.3 ROS on Ubuntu](1_3_ROSOnUbuntu)
* [1.4.2 TurtleBot2](1_4_2_TurtleBot2)

When launching the `getting_started3.launch` file (see [this tutorial](1_4_2_TurtleBot2)), the [TurtleBot2](http://www.turtlebot.com/turtlebot2/) appears in its default world in [Gazebo](http://gazebosim.org/)
![Gazebo](img/Gazebo.PNG)<br />
Now we want to import the map to [Unity3D](https://unity3d.com/) using [Gazebo](http://gazebosim.org/) and the topic`/map`.
Therefor, the topic `/map` has to be published.
* go to the directory of the desired map, f. e.:
```
$ cd /opt/ros/kinetic/share/turtlebot_gazebo/maps
```
* run the [`map_server`](http://wiki.ros.org/map_server) and select the desired map, f. e.:
```
$ rosrun map_server map_server playground.yaml
```
This will publish the topic `/map` containing the information about the selected world `playground.yaml` as `/nav_msgs/OccupancyGrid`

Furthermore, some additional scripts are needed in [Unity3D](https://unity3d.com/):
* `MapSubscriber.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `MapCell.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `MapMesh.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `MapProcessor.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `MapVisualizer.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)
* `RosConnector.cs` (`/PATH_TO_YOUR_UNITY_PROJECT/Assets/RosSharp/Scripts/`)

* Drag and drop the scripts `RosConnector.cs`, `MapSubscriber.cs` and `MapProcessor.cs` from the Project window to the Hierarchy window of the GameObject `RosConnector`<br />
* Drag and drop the script `MapVisualizer.cs` from the Project window to the Hierarchy window of the GameObject `Map`<br />

Now all required scripts are included and the map can be imported.

* When the `Play` button in pressed, the ROS terminal will show that a client has connected:
```
[INFO] [1512402988.717224, 242.320000]: Client connected.  1 clients total.
[INFO] [1512402988.937690, 242.540000]: [Client 4] Subscribed to /map
```


[&leftarrow; Previous Tutorial: 3.2.2 Animating a robot model using /odom](3_2_2_AnimatingRobotModelUsingOdom)<br />
[:house:](Home)

----
© Siemens AG, 2017
Author: Verena Röhrl (verena.roehrl@siemens.com)
