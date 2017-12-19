# Hardware Independence

**ROS# is free of code that _requires_:**
* real robots or specific ROS systems
* particular input/output devices (VR/AR glasses gamepad, joystick, 3D mouse, etc.)


**Testability**

All you need to fully test all features of ROS# is:
* a ROS system with open source ROS packages,
    * either running on a virtual machine as discribed [here](https://github.com/siemens/ros-sharp/wiki/User_Inst_UbuntuOnOracleVM),
    * or on a separate computer connected via Ethernet
* a common PC with Unity

**Maintainability**

Supporting certain input/output devices or robots would dramatically increase our maintenance effort:
* Every few months new devices and robots become available, every few days their SDKs are updated, often some devices support certain platforms only.

**Configurability**

* The **Subscriber & Publisher Examples** are generic such that, depending on the corresponding ROS system, ROS# can directly be used for a variety of ROS systems operating real robots.
* The **Controller Input** is based on Unity's [Input Axes](https://docs.unity3d.com/ScriptReference/Input.GetAxis.html) and [Input Buttons](https://docs.unity3d.com/ScriptReference/Input.GetButton.html) such that all controls can be quickly adjusted via Unity's [InputManager](https://docs.unity3d.com/Documentation/Manual/class-InputManager.html)

* The **Manager + (Processor) + {Publisher/Subscriber} Concept** is designed such that the code can be adjusted to specific robots or input/output devices by touching individual light-weight classes only.

**Extensibility**

* Do you have some code for your AR glasses and your ROS project that you want to make available to the public? Please go ahead and publish your ROS# extension on your Github repository.
* Ideally please design your extension for individual hardware or devices as a Unity asset package that can be loaded in addition to ROS# (e.g. RosSharpHololens.unitypackage).
* Please tell us about your extension. We'll be happy to provide a link to your project.

---

© Siemens AG, 2017

Author: Dr. Martin Bischoff (martin.bischoff@siemens.com)
