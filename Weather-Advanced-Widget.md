## Configuration
<dl>
  <dt>Type</dt>
  <dd>weather-advanced</dd>
  <dt>Items</dt>
  <dd>
    <table>
      <tr>
        <th>Type</th>
        <th>Element</th>
        <th>Item</th>
        <th>Required</th>
        <th>Units</th>
      </tr>
      <tr valign="top">
        <td>condition</td>
        <td>Text</td>
        <td>String</td>
        <td>Yes</td>
        <td></td>
      </tr>
      <tr valign="top">
        <td>condition-caption</td>
        <td>Text</td>
        <td>String</td>
        <td>No</td>
        <td></td>
      </tr>
      <tr valign="top">
        <td>temperature</td>
        <td>Text</td>
        <td>Number</td>
        <td>Yes</td>
        <td></td>
      </tr>
      <tr valign="top">
        <td>precipitation</td>
        <td>Text</td>
        <td>Number</td>
        <td>Yes</td>
        <td></td>
      </tr>
      <tr valign="top">
        <td>humidity</td>
        <td>Text</td>
        <td>Number</td>
        <td>Yes</td>
        <td></td>
      </tr>
      <tr valign="top">
        <td>wind-speed</td>
        <td>Text</td>
        <td>Number</td>
        <td>Yes</td>
        <td>
          kph (default)<br />
          mph<br />
          mps
        </td>
      </tr>
      <tr valign="top">
        <td>wind-direction</td>
        <td>Text</td>
        <td>String</td>
        <td>No</td>
        <td></td>
      </tr>
      <tr valign="top">
        <td>pressure</td>
        <td>Text</td>
        <td>Number</td>
        <td>Yes, only 2x2 size</td>
        <td>
          mb (default)<br />
          in
        </td>
      </tr>
      <tr valign="top">
        <td>dewpoint</td>
        <td>Text</td>
        <td>Number</td>
        <td>Yes, only 2x2 size</td>
        <td></td>
      </tr>
      <tr valign="top">
        <td>visibility</td>
        <td>Text</td>
        <td>Number</td>
        <td>Yes, only 2x2 size</td>
        <td>
          km (default)<br />
          mi
        </td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>2x1</dd>
  <dt>Additional sizes</dt>
  <dd>
    2x2<br />
    3x1
  </dd>
</dl>

### Additional notes
* Condition item expects commonId from [weather binding](https://github.com/openhab/openhab/wiki/Weather-Binding). All values are supported.
* If <i>condition-caption</i> is not specified, default condition text based on <i>condition</i> item is used
* Widget label is not required, but expected. Otherwise, default widget title will be used.

## Examples

##### Default size
```
Frame label="New York {widget:weather-advanced}" {
  Text item=Weather_Condition label="{item:condition}"
  Text item=Weather_Temperature label="{item:temperature}"
  Text item=Weather_Precipitation label="{item:precipitation}"
  Text item=Weather_Humidity label="{item:humidity}"
  Text item=Weather_Wind_Speed label="{item:wind-speed}"
  Text item=Weather_Wind_Direction label="{item:wind-direction}"
}
```
[[images/widget-weather-advanced-1.png]]

##### No label, no wind direction
```
Frame label="{widget:weather-advanced}" {
  Text item=Weather_Condition label="{item:condition}"
  Text item=Weather_Temperature label="{item:temperature}"
  Text item=Weather_Precipitation label="{item:precipitation}"
  Text item=Weather_Humidity label="{item:humidity}"
  Text item=Weather_Wind_Speed label="{item:wind-speed}"
}
```
[[images/widget-weather-advanced-2.png]]

##### 2x2 size, default units
```
Frame label="New York {widget:weather-advanced,size:2x2}" {
  Text item=Weather_Condition label="{item:condition}"
  Text item=Weather_Condition_Caption label="{item:condition-caption}"
  Text item=Weather_Temperature label="{item:temperature}"
  Text item=Weather_Precipitation label="{item:precipitation}"
  Text item=Weather_Humidity label="{item:humidity}"
  Text item=Weather_Wind_Speed label="{item:wind-speed}"
  Text item=Weather_Wind_Direction label="{item:wind-direction}"
  Text item=Weather_Dewpoint label="{item:dewpoint}"
  Text item=Weather_Pressure label="{item:pressure}"
  Text item=Weather_Visibility label="{item:visibility}"
}
```
[[images/widget-weather-advanced-4.png]]

##### 2x2 size, custom units
```
Frame label="New York {widget:weather-advanced,size:2x2}" {
  Text item=Weather_Condition label="{item:condition}"
  Text item=Weather_Condition_Caption label="{item:condition-caption}"
  Text item=Weather_Temperature label="{item:temperature}"
  Text item=Weather_Precipitation label="{item:precipitation}"
  Text item=Weather_Humidity label="{item:humidity}"
  Text item=Weather_Wind_Speed label="{item:wind-speed,unit:mph}"
  Text item=Weather_Dewpoint label="{item:dewpoint}"
  Text item=Weather_Pressure label="{item:pressure,unit:in}"
  Text item=Weather_Visibility label="{item:visibility,unit:mi}"
}
```
[[images/widget-weather-advanced-3.png]]

##### 3x1 size
```
Frame label="New York {widget:weather-advanced,size:3x1}" {
  Text item=Weather_Condition label="{item:condition}"
  Text item=Weather_Condition_Caption label="{item:condition-caption}"
  Text item=Weather_Temperature label="{item:temperature}"
  Text item=Weather_Precipitation label="{item:precipitation}"
  Text item=Weather_Humidity label="{item:humidity}"
  Text item=Weather_Wind_Speed label="{item:wind-speed}"
  Text item=Weather_Wind_Direction label="{item:wind-direction}"
  Text item=Weather_Pressure label="{item:pressure}"
}
```
[[images/widget-weather-advanced-5.png]]