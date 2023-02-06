Currently I am building using Visual Studio 2015 and .NET 4.5.2. There are dependencies to the following libraries:

[Helix 3D toolkit](https://github.com/helix-toolkit) - for 3d toolpath rendering (required)

[Vector3 library](https://github.com/dickiepotter/Vector) - for some 3d calculations (required)

[AForge libraries](http://www.aforgenet.com/framework/downloads.html) - for camera control (optional)

[websocket-sharp](https://github.com/sta/websocket-sharp) - for streaming via websocket (optional)

The references to the Aforge libraries can be removed if the _Conditional compilation symbol_ `ADD_CAMERA` is removed from the GCode Sender projects _Properties_.

The references to the websocket-sharp library can be removed if the _Conditional compilation symbol_ `USEWEBSOCKET` is removed from the CNC Core and GCode Sender projects _Properties_.

---
2023-02-06