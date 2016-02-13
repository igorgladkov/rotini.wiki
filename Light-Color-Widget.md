## Configuration
<dl>
  <dt>Type</dt>
  <dd>light-color</dd>
  <dt>Items</dt>
  <dd>
    <table>
      <tr>
        <th>Element</th>
        <th>Item</th>
        <th>Required</th>
      </tr>
      <tr>
        <td>Colorpicker</td>
        <td>Color</td>
        <td>Yes</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>1x1</dd>
  <dt>Additional sizes</dt>
  <dd>None</dd>
</dl>

### Additional notes
* Color item used in this widget should not be persisted with rrd4j (see: [#35](../issues/35))

## Examples
```
Frame label="Living Room {widget:light-color}" {
  Colorpicker item=Light_Color_Living_Room
}
```
[[images/widget-light-color.png]]