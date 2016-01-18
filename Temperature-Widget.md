## Configuration
<dl>
  <dt>Type</dt>
  <dd>temperature</dd>
  <dt>Items</dt>
  <dd>
    <table>
      <tr>
        <th>Type</th>
        <th>Element</th>
        <th>Item</th>
        <th>Required</th>
      </tr>
      <tr>
        <td>temperature</td>
        <td>Text</td>
        <td>Number</td>
        <td>Yes</td>
      </tr>
      <tr>
        <td>humidity</td>
        <td>Text</td>
        <td>Number</td>
        <td>No</td>
      </tr>
      <tr>
        <td>air-quality</td>
        <td>Text</td>
        <td>Number</td>
        <td>No</td>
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
Frame label="Temperature {widget:temperature}" {
  Text item=Home_Temperature label="{item:temperature}"
}
```
[[images/widget-temperature.png]]

```
Frame label="Temperature {widget:temperature}" {
  Text item=Home_Temperature label="{item:temperature}"
  Text item=Home_Humidity label="{item:humidity}"
  Text item=Home_CO2 label="{item:air-quality}"
}
```
[[images/widget-temperature-humidity-air.png]]

```
Frame label="Temperature {widget:temperature}" {
  Text item=Home_Temperature label="{item:temperature}"
  Text item=Home_Humidity label="{item:humidity}"
}
```
[[images/widget-temperature-humidity.png]]

```
Frame label="Temperature {widget:temperature}" {
  Text item=Home_Temperature label="{item:temperature}"
  Text item=Home_CO2 label="{item:air-quality}"
}
```
[[images/widget-temperature-air.png]]
