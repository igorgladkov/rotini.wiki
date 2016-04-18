## Configuration
<dl>
  <dt>Type</dt>
  <dd>energy</dd>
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
          <a href="Widget-Units">unit</a>: W, V, A, mA<br />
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
Frame label="House {widget:energy}" {
  Text item=Meter_House_Power label="{unit:W,max:1500}"
}
```
[[images/widget-energy-1.png]]

```
Frame label="Outlet {widget:energy}" {
  Text item=Meter_Outlet_Voltage label="{unit:V,max:200}"
}
```
[[images/widget-energy-2.png]]

```
Frame label="Office {widget:energy}" {
  Text item=Meter_Office_Current label="{unit:mA,max:10000}"
}
```
[[images/widget-energy-3.png]]