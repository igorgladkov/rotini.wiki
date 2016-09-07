### 0.26.110
##### Improvements
- Notification for [incompatible sitemaps](Sitemaps#compatibility) (non-compatible sitemaps will be filtered out in the next release)
- Requirement to [setup a special ping item](Additional-Steps-for-OpenHAB-1.x-Users) on the server for OpenHAB 1.x users to detect broken live item updates (check itself will be enabled in the next release)

##### Fixes
- Crash fixes for MJPEG streams
- Other small bug fixes

### 0.25.108
- Bug fixes

### 0.25.107
- Bug fixes

### 0.25.106
##### Fixes
- Pin secured widgets do not perform action after pin is verified [#169](../issues/169)
- Window Sensor widget does not accept switch item [#174](../issues/174)
- More clarity in last location report status [#155](../issues/155)
- Pin dialog doesn't fit on smaller screens in landscape mode [#113](../issues/113)
- Crash fix after rotation while pin dialog is open

### 0.24.104
##### Experimental
- Support for [item updates through MQTT](Experimental#mqtt-event-stream)

##### Fixes
- Number of crash fixes

### 0.23.103
- Bug fixes and small improvements

### 0.23.101
- Bug fixes

### 0.23.100
##### Experimental
- Announcements (voice announcement on item update)

##### New
- Inverted state support for all contact, switch or roller-shutter items (includes [#167](../issues/167))

##### Fixes
- Image is not refreshing in Camera widget
- Various fixes for [Garage Door](Garage-Door-Widget) and [Window Blinds](Window-Blinds-Widget) widgets

### 0.22.99
##### Experimental
- [Garage Door](Garage-Door-Widget) widget
- [Window Blinds](Window-Blinds-Widget) widget

##### Improvements
- Support for a state based on contact item in [Switch](Switch-Widget) widget
- Variables replacement support in Tasker plugin

##### Removed
- Deprecated button-on and button-off widgets

### 0.21.98
##### New
- Embedded pages in [Room View](Room-View-Widget) widget

### 0.20.96
##### Improvements
- Support for `tilted` state in Window Sensor widget [#159](../issues/159)
- Ability to filter new icons in Help - Icons

##### Fixes
- Items are not loaded from OH2 in Tasker plugin [#152](../issues/152)
- Other bug and crash fixes

### 0.19.95
- Bug fixes

### 0.19.94
##### New
- 45 new icons
- Steps [measurement unit](Widget-Units)

### 0.18.93
- Bug fixes

### 0.18.91
##### New
- [Room View](Room-View-Widget) widget

##### Improvements
- Custom order, custom icons and generic switch/sensor items for [Room widget](Room-Widget)

### 0.17.90
- Bug fixes

### 0.17.89
- Bug fixes

### 0.17.86
##### New
- Connection status information in Help section
- Megawatt-hour and gigawatt-hour [units](Widget-Units)    

##### Improvements
- Support for 3x1 size in [Weather Advanced widget](Weather-Advanced-Widget) [#126](../issues/126)

##### Fixes
- [Scene widget](Scene-Widget) icons displayed in wrong order [#151](../issues/151)
- [Weather Forecast widget](Weather-Forecast-Widget) does not size automatically based on number of configured items

### 0.16.84
##### New
- 66 new icons
- List of icons in Help section

##### Fixes
- Tasker plugin is stuck in loading state [#152](../issues/152)

### 0.15.83
##### New
- Help section that contains information about the app and various diagnostics (more will be added later)

### 0.14.82
- Bug fixes

### 0.14.80
##### Improvements
- Screensaver can now be adjusted to minimize screen burn-in
- Improved [Button widget](Button-Widget) with icon and custom command support [#84](../issues/84)
- Simplified icon configuration for widgets and items (e.g. {icon:fan})

##### Fixes
- Clock screensaver date format is not localized ([bug report](https://plus.google.com/118235989122109090731/posts/XGhZGx52TZ9))
- Day labels are not updated in [Weather Forecast widget](Weather-Forecast-Widget) through midnight [#122](../issues/122)

### 0.13.79
- Bug fixes

### 0.13.76
##### Improvements
- Support for [millisecond units](Widget-Units)

##### Fixes
- Several bug and crash fixes

### 0.13.75
##### New
- Ability to report device location back to a server (experimental feature).  

##### Fixes
- Unable to connect when on non-local wifi [#125](../issues/125)

##### Location Details  
Location coordinates or address can report to specified items (both should be String, Location is not supported yet).  
Location is reported every 10 seconds when the app is open and every minute when it's inactive.  
More options, including geofencing, will be added later.

### 0.12.72
##### New
- [Room widget](Room-Widget)

### 0.11.71
##### Fixes
- Widgets lose transparency when page has a backdrop after swipe-to-refresh [#140](../issues/140)

### 0.11.69
##### Improvements
- Showing more details for widget configuration errors

##### Fixes
- Several bug and crash fixes

### 0.11.67
##### Improvements
- Swipe-to-refresh support for sitemap tabs
- Periodic auto-refresh for selected sitemap (every minute) and list of sitemaps (every 10 minutes) while the app is active

##### Fixes
- Some connections are not closed after application goes into background

### 0.10.64
##### Improvements
- Support for multiple sitemap densities (adjustable in settings)
- Ability to set custom icon for a [sitemap](../Sitemaps)
- List of [sitemaps](../Sitemaps) is now sorted alphabetically

### 0.9.63
##### New
- [Camera widget](Camera-Widget)

##### Improvements
- Various [screensaver](Screensaver) changes

##### Fixes
- Screensaver timeout timer not reset at item update [#133](../issues/133)

### 0.8.62
##### New
- Clock screensaver (timeout or item state based)

##### Improvements
- Support for spinner configuration for Mode widget [#47](../issues/47)

##### Fixes
- Mode widget doesn't always trigger when selecting a mode bug [#112](../issues/112)
- Image widget shows incorrect or switched images [#131](../issues/131)
- Sitemap selection is switched by itself to first sitemap in the list [#132](../issues/132)
- Other crash fixes

### 0.7.58
##### Improvements
- Performance improvements throughout the app (major internal changes)
- Support for RPM unit [#114](../issues/114)

##### Fixes
- Crash when using PIN on Android 4.4 [#109](../issues/109)
- Crash during setup when using self-signed certificate on Android 4.4 [#121](../issues/121)
- Backdrop image should refresh when associated item has been updated
- Other bug and crash fixes

### 0.6.46
##### New
- [Scene](Scene-Widget) widget
- Support for alternative remote server access [#44](../issues/44)
- 7 new [icons](Widget-Icons) (also, memory icon has been updated)

##### Improvements
- Support for PIN in [Mode](Mode-Widget) widget [#81](../issues/81)
- Support for 2x2 size in [Mode](Mode-Widget) widget
- Ability to set an icon to any mode in [Mode](Mode-Widget) widget
- All PIN secured widgets will have 10 second interval to change a state without asking for a pin again
- Support for satellite, hybrid, and terrain maps in Map Advanced widget [#31](../issues/31)
- Network connectivity notification and auto-reload on reconnect

##### Fixes
- Gauge group sizing broken when there is only one row [#101](../issues/101)
- Other bug and crash fixes

### 0.5.44
- Improvement: Performance improvements

### 0.5.42
- New: [Linear Gauge Group](Linear-Gauge-Group-Widget) widget

### 0.5.41
- New: Support for Android 4.4 (early release)
- Improvement: Improved widget layout and sizing for both fullscreen and regular modes (this will most likely change number of columns and/or rows that is shown for most devices)
- Improvement: Performance improvements for widget that refresh often
- Fix: Icons disappearing in gauge-group [#99](../issues/99)
- Fix: Group Gauges displays wrong icons [#96](../issues/96)
- Fix: Icons become grayed out in some widgets [#70](../issues/70)
- Fix: Crash when you exit the app (using back button) in landscape mode on Android 5.0 [#41](../issues/41)
- Fix: Widgets do not fill vertical space on Android 5.0 in fullscreen mode [#42](../issues/42)
- Fix: Broken layout after a value update in [Gauge Group](Gauge-Group-Widget) widget
- Fix: Incorrect order of gauges in [Gauge Group](Gauge-Group-Widget) widget
- Fix: Prevent usage of voice commands on systems that don't support it 
- Other bug fixes

### 0.4.40
- New: [Gauge Group](Gauge-Group-Widget) widget
- Improvement: Support for all-day events in [Calendar](Calendar-Widget) widget [#95](../issues/95)

### 0.4.39
- New: [Calendar](Calendar-Widget) widget (early release) [#58](../issues/58)
- Fix: Invalid widget error when using derived measurement units in Gauge widget

### 0.4.38
- Improvement: Over 40 [new icons](Widget-Icons)
- Improvement: Additional [measurement units](Widget-Units)

### 0.4.37
- New: [[Energy Widget]]
- New: [[Weight Widget]]
- New: [[Gauge Widget]]
- Fix: Crash when switch widget configuration is missing an icon [#94](../issues/94)
- Other bug fixes

### 0.4.36
- Improvement: Slight design tweaks for some widgets
- Fix: Broken state for few widgets in OH2 when state is undefined [#85](../issues/85)
- Other bug fixes

### 0.4.35
- Bug fixes

### 0.4.34
- Bug fixes

### 0.4.33
- New: Support for Player item configuration in Music widget [#82](../issues/82)

### 0.4.32
- Bug fixes

### 0.4.31
- New: OpenHAB 2.0 support (early release)

### 0.3.28
- New: PIN secured [sitemaps](Sitemaps#pin-security)
- New: PIN secured widgets: [Button](Button-Widget), [Switch](Switch-Widget), [Light Switch](Light-Switch-Widget), [Outlet](Outlet-Widget)

### 0.3.27
* Improvement: Ability to set units in [Weather Advanced](Weather-Advanced-Widget) widget
* Improvement: Wind direction item is now optional in [Weather Advanced](Weather-Advanced-Widget) widget [#64](../issues/64)

### 0.3.26
* New: Support for self-signed certificates [#68](../issues/68)
* Improvement: Support for client-side album cover updates in [Music](Music-Widget) widget (_cover_ item is still supported as before)
* Improvement: Ability to specify separate portrait and landscape [backdrop images](Sitemaps#backdrop) [#55](../issues/55)
* Improvement: Secure HTTP server setup uses 443 port by default, unless specified explicitly
* Fix: Item missing error in [Light Color Advanced](Light-Color-Advanced-Widget) widget when using a group item [#71](../issues/71)

### 0.3.25
* New: [Light Color Advanced](Light-Color-Advanced-Widget) widget
* New: Full icon support ([list of icons](Widget-Icons))
* Fix: Icon related bugs

### 0.3.24
* Fix: Crash from uninitialized values in weather widgets

### 0.3.23
* New: [Weather Forecast](Weather-Forecast-Widget) widget ([#2](../issues/2))
* Improvement: Redesigned [Weather](Weather-Widget) and [Weather Advanced](Weather-Advanced-Widget) widgets.
  * Configuration changes:
    * Previous _weather-simple_ widgets are now _weather_ widgets
    * Previous _weather_ widgets are now _weather-advanced_ widgets
    * Some 1x2 and 1x1 have been removed, see related widget pages for details
* Fix: [#59](../issues/59) App cannot be installed on devices without microphone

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