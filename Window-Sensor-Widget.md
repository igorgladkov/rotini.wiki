## Configuration
<dl>
  <dt>Type</dt>
  <dd>window-sensor</dd>
  <dt>Items</dt>
  <dd>
    <table>
      <tr>
        <th>Type</th>
        <th>Element</th>
        <th>Item</th>
        <th>Required</th>
        <th>Config</th>
      </tr>
      <tr valign="top">
        <td><i>default</i></td>
        <td>Text</td>
        <td>Contact<br />Switch</td>
        <td>Yes</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>1x1</dd>
  <dt>Additional sizes</dt>
  <dd>None</dd>
</dl>

## Examples

#### Default
###### example.sitemap
```
Frame label="Living Room {widget:window-sensor}" {
  Text item=Sensor_Window_Living_Room
}
```
###### example.sitemap
```
Contact Sensor_Window_Living_Room {
  zwave="11:command=sensor_binary,respond_to_basic=true"
}
```

#### Inverted state
###### example.sitemap
```
Frame label="Living Room {widget:window-sensor}" {
  Text item=Sensor_Window_Living_Room label="{inverted:true}"
}
```
###### example.sitemap
```
Contact Sensor_Window_Living_Room {
  zwave="11:command=sensor_binary,respond_to_basic=true"
}
```