## Configuration
<dl>
  <dt>Type</dt>
  <dd>binary-sensor</dd>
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
Frame label="Noise Sensor {widget:binary-sensor}" {
  Text item=Sensor_Noise
}
```
###### example.sitemap
```
Contact Sensor_Noise
```

#### Inverted state
###### example.sitemap
```
Frame label="Noise Sensor {widget:binary-sensor}" {
  Text item=Sensor_Noise label="{inverted:true}"
}
```
###### example.sitemap
```
Contact Sensor_Noise
```