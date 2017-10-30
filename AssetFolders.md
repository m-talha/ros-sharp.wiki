# ROS# Asset Folders #

We use the following Asset Folder structure for organizing ROS# Assets in Unity3D:

* `RosSharp`
    * `MeshImport`: Scripts for proper import of meshes (.dae and .stl files) to Unity3D  
    * `UrdfImport`: UrdfImporter-specific Extensions for Unity3D 
    * `Plugins`: dlls
    * `Scripts`: additional Scripts required by RosSharp
    * `ModelPatchers`: Automatic Patchers used in Unity Editor on imported URDF Models for typical Unity3D integration tasks
    * `RosCommunication`: Scripts for typical runtime communication between ROS and Unity3D GameObjects

`Editor` subfolders are used for all Editor-specific assets which are excluded from builds at runtime.

----
© Siemens AG, 2017
Author: Dr. Martin Bischoff (martin.bischoff@siemens.com)
