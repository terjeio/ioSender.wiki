#### Open file:

GCode files can be dropped on the _Program_ list or the "3D View" frame as well as opened via _File > Open_.

_.drl_ \(Excellon\) and _.plt_ \(HPGL\) can also be opened this way, they will be converted to GCode on load. Note that this functionality is experimental.  
Excellon files will be converted to `G81` canned cycle for drilling movements, this is only supported by grblHAL.

---

#### Jogging:

Jogging is via the cursor and `<Page Up>` and `<Page Down>` keys or the UI jog panel if enabled.  
If A-axis is enabled it can be jogged by the `<Home>` and `<End>` keys.

`<Ctrl>`+`<Keypad 0>` for selecting jog panel step size 1 \(shortest\). <sup>*</sup>   
`<Ctrl>`+`<Keypad 1>` for selecting jog panel step size 2. <sup>*</sup>  
`<Ctrl>`+`<Keypad 2>` for selecting jog panel step size 3. <sup>*</sup>  
`<Ctrl>`+`<Keypad 3>` for selecting jog panel step size 4 \(longest\).   
`<Ctrl>`+`<Keypad 4>` for selecting jog panel feed rate 1 \(slowest\).  
`<Ctrl>`+`<Keypad 5>` for selecting jog panel feed rate 2.  
`<Ctrl>`+`<Keypad 6>` for selecting jog panel feed rate 3.  
`<Ctrl>`+`<Keypad 7>` for selecting jog panel feed rate 4 \(fastest\).
`<End>` cancel jog motion if jog mode is jog panel only.

With NumLock enabled:

Numeric keypad `<4>` for decrementing jog panel step size. <sup>*</sup>  
Numeric keypad `<6>` for incrementing jog panel step size. <sup>*</sup>  
Numeric keypad `<2>` for decrementing jog panel feed rate.  
Numeric keypad `<8>` for incrementing jog panel feed rate.  

When continuous keypad jogging is enabled:

Use `<Shift>` for faster feed rate or `<Ctrl>` for step jogging.

<sup>*</sup> Jogging with the `<Ctrl>` modifier pressed will use step values from the jog panel if linked in _Settings: App_.

[grblHAL](https://github.com/grblHAL) has [settings](https://github.com/grblHAL/core/wiki/Additional-or-extended-settings) for feed rate and distance to use for continuous jogging.  
N-key rollower support is enabled meaning that all axes can be jogged simultaneously. Note that not all keyboards allows this, e.g. my laptop keyboard is limited to 2-key rollover.

---

#### 3D Viewer:

Mouse wheel for zoom, zoom center at mouse pointer.

Right button click + drag for 3D rotate.

`<Shift>` + right button click + drag for panning.

---

#### Other keyboard shortcuts:

`<Space bar>` for feed hold.  
`<Alt>`+`<R>` for cycle start or starting a probing sequence.  
`<Alt>`+`<S>` for stop.  
`<Ctrl>`+`<H>` for homing the machine.  
`<Ctrl>`+`<U>` for unlocking the controller.  
`<Ctrl>`+`<Shift>`+`<R>` for resetting the controller.  
`<Ctrl>`+`<Shift>`+ _axis letter_ for zeroing an axis. _axis letter_ is `X`,`Y`,`Z`,`A`,`B` or `C`.  
`<Ctrl>`+`<Shift>`+`<0>` for zeroing all axes.  
`<Ctrl>`+`<+>` for incrementing feed rate override by 10%.  
`<Ctrl>`+`<->` for decrementing feed rate override by 10%.  
`<Ctrl>`+`<Shift>`+`<+>` for incrementing feed rate override by 1%.  
`<Ctrl>`+`<Shift>`+`<->` for decrementing feed rate override by 1%.  
`<Ctrl>`+`<G>` for toggling 3D viewer grid visibility.  
`<Ctrl>`+`<J>` for toggling 3D viewer job boundary rectangle visibility.  
`<Ctrl>`+`<W>` for toggling 3D viewer machine work envelope boundary rectangle visibility.  
`<Ctrl>`+`<R>` for restoring saved 3D viewer view.    
`<Ctrl>`+`<V>` for resetting default 3D viewer view.    

In _Probing_ tab:

`<Ctrl>`+`<Shift>` to enable keyboard jogging. Note: keyboard jogging will be disabled again as soon as focus is given to an input field.

General:

Press `<Alt>` to see shortcuts available for menu entries and flyout buttons, the shortcut key will then be underlined. E.g. `<Alt>`+`<J>` will toggle visible status for the _Jog_ flyout.

---

#### Setting current position:

The DRO fields are editable when clicked on, enter the desired value and press `<Enter>` to confirm or click outside the DRO to cancel.

---

#### Vectric direct output "hack":

The [Vectric Direct Output](https://github.com/terjeio/ioSender/wiki/Vectric-Direct-Output) functionality can be used to load GCode programs into the sender when double-clicking on the file in Explorer.
To do that associate the filetype with `AppLaunch.exe` in the installation folder.
The easiest way to do that is double-clicking on a GCode file that is not associated with any program and follow this procedure:

![File associate 1](images/assoc1.png)

![File associate 1](images/assoc2.png)

Select _Browse..._, navigate to the installation folder and select `AppLaunch.exe`. Double-clicking the file will now open it in the sender, starting it if not already running.

__Warning!__ Removing the association is [not as easy](https://superuser.com/questions/49615/how-do-you-remove-a-default-program-association-for-file-types-in-windows-7) - do not add this shortcut unless you really want this functionality.

---
2025-02-17