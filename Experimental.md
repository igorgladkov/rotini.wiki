## MQTT event stream
This feature allows the app to receive item updates through MQTT, instead of standard OpenHAB API. This could be especially useful for OpenHAB 1.x users who experience issues with live item updates.

### MQTT binding setup
1. Install [MQTT binding](https://github.com/openhab/openhab/wiki/MQTT-Binding)
2. Configure [event bus](https://github.com/openhab/openhab/wiki/MQTT-Binding#event-bus-binding-configuration) - at least `broker` and `statePublishTopic` properties should be configured
```
  mqtt-eventbus:broker=mqtt-home
  mqtt-eventbus:statePublishTopic=openhab/items/${item}/state
```

### App settings
1. Go to Settings -> Experimental -> MQTT event stream
2. Enable the feature
3. Provide MQTT server URL (it should include a port number):  
`tcp://192.168.0.1:1883`
4. Provide MQTT topic - it should be exactly as specified in `statePublishTopic` property in binding config:  
`openhab/items/${item}/state`

### Additional notes
When MQTT event streaming is **enabled**, the default OpenHAB API for item updates is **disabled**, so MQTT would be the **only** way to get the updates. However, initial data load and periodic refreshes for sitemaps and items will still be loaded directly through OpenHAB API.