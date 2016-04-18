## Configuration
<dl>
  <dt>Type</dt>
  <dd>weight</dd>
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
          <a href="Widget-Units">unit</a>: g, kg, lb, oz<br />
          max: <i>number</i>
        </td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>1x1</dd>
  <dt>Additional sizes</dt>
  <dd>None</dd>
</dl>

## Examples
```
Frame label="Weight {widget:weight}" {
  Text item=Scales_Kitchen label="{unit:g,max:1250}"
}
```
[[images/widget-weight-1.png]]

```
Frame label="Brad {widget:weight}" {
  Text item=Scales_Bathroom label="{unit:lb,max:250}"
}
```
[[images/widget-weight-2.png]]

```
Frame label="Angelina {widget:weight}" {
  Text item=Scales_Bathroom label="{unit:lb,max:250}"
}
```
[[images/widget-weight-3.png]]