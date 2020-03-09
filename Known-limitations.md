* Program limits display

This does not always show the limits correctly when arcs are used. On todo list for fix.

* Jogging

The current grbl releases other than [grblHAL](https://github.com/terjeio/grblHAL) and my fork of [grbl-Mega](https://github.com/terjeio/grbl-Mega) does not handle the jog cancel in a proper way. This may result in jog motions continuing after jog keys are released.

* Rendering of large gcode programs take a long time.

On todo list for fix. A better library has to be used, until then the _3D View_ tab can be disabled in the configuration file if this is a problem. **Fixed in the** [latest release](https://github.com/terjeio/Grbl-GCode-Sender/releases).