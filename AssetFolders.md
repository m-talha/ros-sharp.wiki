# ROS# Asset Folders #

We use the following Asset Folder structure for organizing ROS# Assets in Unity3D:

* `RosSharp`
    * `Editor`: all Editor-specific assets which are excluded from builds at runtime.
        * `MeshImporter`: Scripts for proper import of meshes (.dae and .stl files) to Unity3D  
        * `UrdfImporter`: UrdfImporter-specific Extensions for Unity3D
        * `UrdfPatcher`: Automatic Patchers used in Unity Editor on imported URDF Models for typical Unity3D integration tasks

    * `Plugins`: dlls
    * `Scripts`: all Scripts and Assets required for runtime functionality in builds

`Editor`

[:house:](Home)

----
� Siemens AG, 2017
Author: Dr. Martin Bischoff (martin.bischoff@siemens.com)
