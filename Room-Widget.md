## Configuration
<dl>
  <dt>Type</dt>
  <dd>room</dd>
  <dt>Items</dt>
  <dd>
    <table>
      <tr>
        <th>Type</th>
        <th>Element</th>
        <th>Item</th>
        <th>Required</th>
      </tr>
      <tr valign="top">
        <td>lights</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
      </tr>
      <tr valign="top">
        <td>fan</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
      </tr>
      <tr valign="top">
        <td>motion</td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
      </tr>
      <tr valign="top">
        <td>door</td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
      </tr>
      <tr valign="top">
        <td>temperature</td>
        <td>Text</td>
        <td>Number</td>
        <td>No</td>
      </tr>
      <tr valign="top">
        <td>humidity</td>
        <td>Text</td>
        <td>Number</td>
        <td>No</td>
      </tr>
      <tr valign="top">
        <td>air-quality</td>
        <td>Text</td>
        <td>Number</td>
        <td>No</td>
      </tr>
      <tr>
        <td colspan="4">Between 3 and 6 item configs could be specified depending on the size</td>
      </tr>
      <tr>
        <td colspan="4">additional info about [[Widget PIN Security]]</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>Adjusted based on the number of items</dd>
  <dt>Additional sizes</dt>
  <dd>
    2x1 (3 items)<br />
    2x2 (6 items)<br />
    3x1 (4-5 items)
  </dd>
</dl>

## Examples

###### Default size
```
Frame label="Bedroom {widget:room}" {
  Switch item=Lights_Bedroom label="{item:lights}"
  Text item=Sensor_Motion_Bedroom label="{item:motion}"
  Text item=Sensor_Door_Bedroom label="{item:door}"
}
```
[[images/widget-room-4.png]]

###### 5 items
```
Frame label="Living Room {widget:room}" {
  Switch item=Lights_Living_Room label="{item:lights}"
  Text item=Sensor_Motion_Living_Room label="{item:motion}"
  Text item=Sensor_Door_Living_Room label="{item:door}"
  Text item=Sensor_Temperature_Living_Room label="{item:temperature}"
  Text item=Sensor_Humidity_Living_Room label="{item:humidity}"
}
```
[[images/widget-room-1.png]]

###### 3x1 size
```
Frame label="Bathroom {widget:room,size:3x1}" {
  Switch item=Lights_Bathroom label="{item:lights}"
  Switch item=Fan_Bathroom label="{item:fan}"
  Text item=Sensor_Door_Bathroom label="{item:door}"
  Text item=Sensor_Temperature_Bathroom label="{item:temperature}"
  Text item=Sensor_Humidity_Bathroom label="{item:humidity}"
}
```
[[images/widget-room-6.png]]

###### 2x2 size
```
Frame label="Living Room {widget:room,size:2x2}" {
  Switch item=Lights_Living_Room label="{item:lights}"
  Switch item=Fan_Living_Room label="{item:fan}"
  Text item=Sensor_Motion_Living_Room label="{item:motion}"
  Text item=Sensor_Door_Living_Room label="{item:door}"
  Text item=Sensor_Temperature_Living_Room label="{item:temperature}"
  Text item=Sensor_Humidity_Living_Room label="{item:humidity}"
}
```
[[images/widget-room-2.png]]

###### PIN secured
```
Frame label="Secret Room {widget:room}" {
  Switch item=Lights_Secret_Room label="{item:lights}"
  Text item=Sensor_Door_Secret_Room label="{item:door}"
  Text item=Sensor_Temperature_Secret_Room label="{item:temperature}"
  Text label="{item:pin} [A6xnQhbz4Vx2HuGl4lXwZ5U2I8iziLRFnhP5eNfIRvQ=]"
}
```
[[images/widget-room-5.png]]