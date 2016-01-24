## Configuration
<dl>
  <dt>Type</dt>
  <dd>weather</dd>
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
        <td>condition</td>
        <td>Text</td>
        <td>String</td>
        <td>Yes</td>
      </tr>
      <tr>
        <td>temperature</td>
        <td>Text</td>
        <td>Number</td>
        <td>Yes</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>2x1</dd>
  <dt>Additional sizes</dt>
  <dd>
    1x1<br />
    3x2
  </dd>
</dl>

### Additional notes
* Condition item expects commonId from [weather binding](https://github.com/openhab/openhab/wiki/Weather-Binding). All values are supported.
* Widget label is not required, but expected. Otherwise, default widget title will be used.

## Examples

##### Default size
```
Frame label="New York {widget:weather}" {
  Text item=Weather_Condition label="{item:condition}"
  Text item=Weather_Temperature label="{item:temperature}"
}
```
[[images/widget-weather-1.png]]

##### No label
```
Frame label="{widget:weather}" {
  Text item=Weather_Condition label="{item:condition}"
  Text item=Weather_Temperature label="{item:temperature}"
}
```
[[images/widget-weather-2.png]]

##### 1x1 size
```
Frame label="New York {widget:weather,size:1x1}" {
  Text item=Weather_Condition label="{item:condition}"
  Text item=Weather_Temperature label="{item:temperature}"
}
```
[[images/widget-weather-3.png]]

##### 3x2 size
```
Frame label="New York {widget:weather,size:3x2}" {
  Text item=Weather_Condition label="{item:condition}"
  Text item=Weather_Temperature label="{item:temperature}"
}
```
[[images/widget-weather-4.png]]