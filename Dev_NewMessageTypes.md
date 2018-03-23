# How to add new Message Types

### 1. Edit [Message.cs](https://github.com/siemens/ros-sharp/blob/master/RosBridgeClient/Message.cs)

```
public class StandardFloat32 : Message
{
    public float data;
    public StandardFloat32()
    {
        data = 0;
    }
}
```

### 2. Edit [MessageTypes.cs](https://github.com/siemens/ros-sharp/blob/master/RosBridgeClient/MessageTypes.cs)
```
public static readonly Dictionary<string, Type> Dictionary = new Dictionary<string, Type>
{
    ...
            { "std_msgs/Float32", typeof(StandardFloat32) },
    ...            
}
```           
### 3. Build [RosBridgeClient.sln](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) in Visual Studio

* Open [RosBridgeClient.sln](https://github.com/siemens/ros-sharp/tree/master/RosBridgeClient) in Visual Studio
* In _Build_ > _Configuration Manager_ select:
    * Active Solution Configuration: __Release__
    * Active Solution Platform: __Any CPU__
* Click _Build_ > __Build Solution__

### 4. Update [RosBridgeClient.dll](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Plugins/RosBridgeClient.dll) in your Unity Project
Copy `RosBridgeClient.dll`
* from `..\RosBridgeClient\bin\Release\`
* to `...\Unity3D\Assets\RosSharp\Plugins\`

### 5. Use your new MessageType in your Unity Project

__Example Publisher Script:__
```
using UnityEngine;
using RosSharp.RosBridgeClient;

[RequireComponent(typeof(RosConnector))]
public class FloatPublisher : MonoBehaviour
{
    public string Topic;
    public float MessageData;

    private StandardFloat32 message;
    private RosSocket rosSocket;
    private int publicationId;

    private void Start()
    {
        rosSocket = GetComponent<RosConnector>().RosSocket;
        publicationId = rosSocket.Advertise(Topic, "std_msgs/Float32");
        message = new StandardFloat32();
    }

    private void Update()
    {
        message.data = MessageData;
        rosSocket.Publish(publicationId, message);
    }
}
```

__Example Subscriber Script:__
```
using UnityEngine;
using RosSharp.RosBridgeClient;

[RequireComponent(typeof(RosConnector))]
public class FloatSubscriber : MonoBehaviour
{
    public string Topic;
    public float MessageData;

    private RosSocket rosSocket;

    private void Start()
    {
        rosSocket = GetComponent<RosConnector>().RosSocket;
        rosSocket.Subscribe(Topic, "std_msgs/Float32", Receive);
    }

    private void Receive(Message message)
    {
        MessageData = ((StandardFloat32)message).data;
    }
}
```
----
© Siemens AG, 2017-2018
Author: Dr. Martin Bischoff (martin.bischoff@siemens.com)
