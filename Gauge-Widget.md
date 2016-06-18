## Configuration
<dl>
  <dt>Type</dt>
  <dd>gauge</dd>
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
        <td>Number</td>
        <td>Yes</td>
        <td>
          <a href="Widget-Units">unit</a>: <i>any</i><br />
          max: <i>number</i>
        </td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>1x1</dd>
  <dt>Additional sizes</dt>
  <dd>2x2</dd>
</dl>

## Examples

##### Default size
```
Frame label="Humidity {widget:gauge}" {
  Text item=Sensor_Bathroom_Humidity label="{unit:%,icon:water}"
}
```
[[images/widget-gauge-1.png]]

##### 2x2 size
```
Frame label="Home Theater {widget:gauge,size:2x2}" {
  Text item=Meter_Home_Theater label="{unit:W,max:200}"
}
```
[[images/widget-gauge-2.png]]
