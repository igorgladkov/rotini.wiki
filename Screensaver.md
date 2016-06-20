### Overview
Screensaver can be configured in the app settings. By default screensaver has 2 minutes timeout and bound to _Screensaver_ item.

### Behavior
Screensaver will be shown when:
- timeout is reached
- bound item's state has been changed

Screensaver will be dismissed when:
- user touches the screen
- bound item's state has been changed
- the app is closed

### Item binding
Either _Switch_ or _Contact_ item is supported. Behavior is slightly different based on what item you choose.  
Note: whenever app is opened, state of bound item at that moment is applied.

##### Switch item state
* ON - screensaver will be shown immediately
* OFF - screensaver will be dismissed immediately and timeout will be reset, if any

##### Contact item state
* OPEN - screensaver will be dismissed immediately
* CLOSED - screensaver timeout will be reset, if any