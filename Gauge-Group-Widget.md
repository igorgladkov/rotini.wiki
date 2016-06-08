## Configuration
<dl>
  <dt>Type</dt>
  <dd>gauge-group</dd>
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
      <tr>
        <td colspan="5">Between 2 and 9 item configs shown above could be specified</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>Adjusted based on the number of items</dd>
  <dt>Additional sizes</dt>
  <dd>
    1x2 (2 items max)<br />
    1x3 (3 items max)<br />
    2x1 (2 items max)<br />
    2x2 (4 items max)<br />
    2x3 (6 items max)<br />
    3x1 (3 items max)<br />
    3x2 (6 items max)<br />
    3x3 (9 items max)
  </dd>
</dl>

## Examples
```
Frame label="ODROID {widget:gauge-group}" {
  Text item=System_Memory_Used label="{unit:MB,max:848,icon:database}"
  Text item=System_CPU label="{unit:%,icon:memory}"
  Text item=System_Disk_Used label="{unit:GB,max:7,icon:hdd}"
  Text item=System_CPU_Temperature label="{unit:deg,max:180,icon:memory}"
}
```
[[images/widget-gauge-group-1.png]]

```
Frame label="Home Theater {widget:gauge-group}" {
  Text item=Meter_Outlet_W label="Power {unit:W,max:200,icon:energy}"
  Text item=Meter_Outlet_A label="Load {unit:A,max:15,icon:energy}"
  Text item=Meter_Outlet_V label="Voltage {unit:V,max:200,icon:energy}"
}
```
[[images/widget-gauge-group-2.png]]