# ROS# Asset Folders #

We use the following Asset Folder structure for organizing ROS# Assets in the Unity3D project:

* `RosSharp`
    * `Editor`: all Editor-specific assets which are excluded from builds at runtime.
        * `MeshImporter`: Scripts for proper import of meshes (.dae and .stl files) to Unity  
        * `UrdfImporter`: UrdfImporter-specific Extensions for Unity
        * `UrdfPatcher`: Automatic Patchers used in Unity Editor on imported URDF Models for typical Unity integration tasks

    * `Plugins`: dlls
    * `Scripts`: all Scripts and Assets required for runtime functionality in builds

`Editor`

----
© Siemens AG, 2017-2018
Author: Dr. Martin Bischoff (martin.bischoff@siemens.com)
