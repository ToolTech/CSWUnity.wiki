Sometimes it´s hard to watch the unity debug output.

The utility "udpviewer.exe" opens up a communication with unity and streams the output to a stand alone console window

`> "UDP Viewer"`

~~~~
> Opened URL 'udp::45455?nic=127.0.0.1&blocking=no&echo=yes' with output 'con:'
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::Initialize Gizmo3D Managed Platform
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::Initialize Gizmo3D Managed Platform - All Set
> 2020-06-29 19:58:25 [8746739399573599439] SceneManager  Debug::Initialize Graph Streaming
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::+-(gzScene):Scene
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::  Radius  :    0.0000
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::  Center  :(    0.0000,    0.0000,    0.0000)
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::  Children count:1
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::  |
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::  +-(gzRoi):Main Roi (U)
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::    Radius  :    0.0000
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::    Center  :(    0.0000,    0.0000,    0.0000)
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::    -- Userdata --
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::    [Name]:UserDataDbInfo [Type]:gzUserDataAttributeContainer
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      [Attrib]:DbI-Database Origin   [Type]:UTMPos   [Val]:33N X6373588.000 Y449127.000 H241.000
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      [Attrib]:DbI-CreationTime      [Type]:str      [Val]:2018-07-03 15:36:39
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      [Attrib]:DbI-LR        [Type]:num      [Val]:46162.109375
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      [Attrib]:DbI-SZ        [Type]:DBSize   [Val]:[1913,-124.870048522949,-33023.19140625,18233,164.472091674804,-16703.189453125]
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      [Attrib]:DbI-Projection        [Type]:str      [Val]:UTM
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      [Attrib]:DbI-Type      [Type]:str      [Val]:gzl
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      [Attrib]:DbI-Author    [Type]:str      [Val]:AMO
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::    Children count:1
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::    Position:(0,0,0)
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::    |
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::    +-(gzRoiNode):
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      Radius  :    0.0000
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      Center  :(    0.0000,    0.0000,    0.0000)
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      Children count:1
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      OrigoAtRoiNodePosition:yes
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      RoiTranslation:yes
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      LoadDistance:100000.0000
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      PurgeDistance:100000.0000
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      Position:(    0.0000,    0.0000,    0.0000)
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      CullRadius:    0.0000
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      |
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::      +-(gzDynamicLoader):
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::        Radius  :    0.0000
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::        Center  :(    0.0000,    0.0000,    0.0000)
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::        Children count:0
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::        AttachID:0
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::        LoadPriority:    0.0000
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::        NodeURL:Maps/jkg_small/jkg_small.gzd
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::        LoadState:no
> 2020-06-29 19:58:25 [8746739399573599439] GizmoSDK  Debug::        Scale:    0.0000
> 2020-06-29 19:58:26 [8746739399573599439] GizmoSDK  Warning::URL Adapter (crossboard_res - FULL.gzd) Error:Could not open 'crossboard_res - FULL.gzd' for reading (File Not Found)
~~~~
