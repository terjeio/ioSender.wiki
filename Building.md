Currently I am building using Visual Studio 2015 and .NET 4.5.2. There are dependencies to the following libraries:

[Helix 3D toolkit WPF, 2.10.0.0](https://github.com/helix-toolkit) - for 3d toolpath rendering (required)

[Vector3 library](https://github.com/dickiepotter/Vector) - for some 3d calculations (required)

[AForge libraries](http://www.aforgenet.com/framework/downloads.html) - for camera control (optional)

[websocket-sharp](https://github.com/sta/websocket-sharp) - for streaming via websocket (optional)

I have placed the libraries in the same folder as the sender projects, references may have to be updated if placed somewhere else.
<br>__NOTE:__ A shortcut for installing the libraries could be to extract them from the latest release and copy the relevant files to the folders they are referenced in the sender projects.

The references to the Aforge libraries can be removed if the _Conditional compilation symbol_ `ADD_CAMERA` is removed from the GCode Sender projects _Properties_.

The references to the websocket-sharp library can be removed if the _Conditional compilation symbol_ `USEWEBSOCKET` is removed from the _CNC Core_ and _ioSender_ and/or _ioSender XL_ projects Properties.

---
2023-02-06