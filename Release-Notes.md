### 0.3.22
* Fix: [#51](../issues/51) Crash when using backdrop on Android 5.0

### 0.3.21
* New: [Backdrop](Sitemaps#backdrop)
* Improvement: [#43](../issues/43) Support for custom action text in [button-on](Button-Widget) and [button-off](Button-Widget) widgets
* Fix: [#23](../issues/23) Command is not sent for some buttons and items with autoupdate: false
* Other bug fixes

### 0.2.20
* New: Protected state support for all switch-like widgets ([switch](Switch-Widget), [light-switch](Light-Switch-Widget), [outlet](Outlet-Widget)).
* Fix: [#30](../issues/30) Image widget cuts off images in some layouts
* Other bug fixes

### 0.2.19
* Improvement: Widget tiles are now snapping to screen edges to always fill vertical space
* Fix: [#34](../issues/34) Tasker plugin crashes when any button is pressed 
* Fix: [#29](../issues/29) Mode widget crashes when item state is not matching any options

### 0.2.18
* Fix: [#32](../issues/32)
* Possible fix for [#35](../issues/35)

### 0.2.17
* Fix: Light color picker not updating corresponding widget after brightness is changed
* Fix: [#14](../issues/14)

### 0.2.16
* **Breaking changes:**
  * {widget:weather-compact} replaced with {widget:weather,size:1x1}
  * {widget:weather-vertical} replaced with {widget:weather,size:1x2}
  * {widget:weather-simple-vertical} replaced with {widget:weather-simple,size:1x2}
  * {widget:music-compact} replaced with {widget:music,size:2x1}
* New: Support for multiple widget sizes for selected widgets (see [Widget Sizes](Widget-Sizes) for more information)
* New: Clock Square widget
* Fix: [#19](../issues/19)

### 0.1.15
* Improvement in reporting on invalid widget configurations: showing default widget with an error when widget type could not be determined, as well as more details about configuration problems for all widgets﻿.

### 0.1.14
* Improvement: Support for humidity and air quality items in Temperature widget.  
* Improvement: Support for sitemaps with only widgets and no subpages (tabs)
* Fix: Temperature widget incorrectly displaying temperatures below 0

### 0.1.13
* **Breaking changes:** Contact sensor widget has been renamed to Binary sensor widget.  
* Improvement: All binary sensor widgets (binary, motion, door, window, water) now allow both switch and contact item types.
* Lots of bug fixes.