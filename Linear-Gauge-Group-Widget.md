## Configuration
<dl>
  <dt>Type</dt>
  <dd>linear-gauge-group</dd>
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
        <td colspan="5">At least 2 and at most 6 item configs shown above could be specified</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>2x1 (adjusted based on the number of items)</dd>
  <dt>Additional sizes</dt>
  <dd>
    2x2<br />
    2x3
  </dd>
</dl>

## Examples

##### 4 items, 2x2 size
```
Frame label="ODROID {widget:linear-gauge-group}" {
  Text item=System_CPU label="CPU Load {unit:%,icon:memory}"
  Text item=System_CPU_Temperaturelabel="CPU Temperature {unit:deg,max:180,icon:memory}"
  Text item=System_Memory_Used label="Memory {unit:MB,max:848,icon:database}"
  Text item=System_Disk_Usedlabel="Storage {unit:GB,max:7,icon:hdd}"
}
```
[[images/widget-linear-gauge-group-1.png]]

##### 2 items, default 2x1 size (title is hidden for this size)
```
Frame label="{widget:linear-gauge-group}" {
  Text item=Openhab_CPU label="OpenHAB Load {unit:%,icon:memory}"
  Text item=Openhab_Memory label="OpenHAB Memory {unit:MB,max:848,icon:database}"
}
```
[[images/widget-linear-gauge-group-2.png]]

##### 3 items, 2x2 size
```
Frame label="Home Theater {widget:linear-gauge-group}" {
  Text item=Meter_Outlet_W label="Power {unit:W,max:200,icon:energy}"
  Text item=Meter_Outlet_A label="Load {unit:A,max:15,icon:energy}"
  Text item=Meter_Outlet_V label="Voltage {unit:V,max:200,icon:energy}"
}
```
[[images/widget-linear-gauge-group-3.png]]