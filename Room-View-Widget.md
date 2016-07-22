## Configuration
<dl>
  <dt>Type</dt>
  <dd>room-view</dd>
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
        <td>photo</td>
        <td>Image</td>
        <td><i>None</i></td>
        <td>Yes</td>
      </tr>
      <tr>
        <td>switch</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
      </tr>
      <tr>
        <td>lights</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
      </tr>
      <tr>
        <td>fan</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
      </tr>
      <tr>
        <td>lock</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
      </tr>
      <tr>
        <td>sensor</td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
      </tr>
      <tr>
        <td>door</td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
      </tr>
      <tr>
        <td>window</td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
      </tr>
      <tr>
        <td>motion</td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
      </tr>
      <tr>
        <td>temperature</td>
        <td>Text</td>
        <td>Number</td>
        <td>No</td>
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
      <tr>
        <td>pin (<a href="Widget-PIN-Security">info</a>)</td>
        <td>Text</td>
        <td>String</td>
        <td>No</td>
      </tr>
      <tr>
        <td colspan="4">Between 2 and 6 item configs could be specified depending on the size.<br />Items can be used more than once. <br />Order of items is preserved in UI</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>Adjusted based on the number of items</dd>
  <dt>Additional sizes</dt>
  <dd>
    2x1 (2-4 items)<br />
    2x2 (2-4 items)<br />
    3x1 (2-6 items)<br />
    3x2 (2-6 items)
  </dd>
</dl>

## Examples

###### Default size
```
Frame label="Living Room {widget:room-view}" {
  Image url="http://localhost/images/living-room.jpeg" label="{item:photo}"
  Switch item=Lights_Living_Room label="{item:lights}"
  Switch item=Fan_Living_Room label="{item:fan}"
  Switch item=Switch_TV label="{item:switch,icon:tv}"
  Switch item=Sensor_Motion_Living_Room label="{item:motion}"
  Switch item=Sensor_Temperature_Living_Room label="{item:temperature}"
}
```
[[images/widget-room-view-1.png]]

###### 2x2 size
```
Frame label="Bedroom {widget:room-view,size:2x2}" {
  Image url="http://localhost/images/bedroom.jpeg" label="{item:photo}"
  Switch item=Lights_Bedroom label="{item:lights}"
  Switch item=Sensor_Motion_Bedroom label="{item:motion}"
  Switch item=Sensor_Door_Bedroom label="{item:door}"
  Switch item=Sensor_Temperature_Bedroom label="{item:temperature}"
}
```
[[images/widget-room-view-2.png]]

###### 2x1 size, custom icons
```
Frame label="Kitchen {widget:room,size:2x1}" {
  Image url="http://localhost/images/kitchen.jpeg" label="{item:photo}"
  Switch item=Lights_Kitchen label="{item:lights}"
  Switch item=Sensor_Motion_Kitchen label="{item:motion}"
  Switch item=Switch_Coffee label="{item:switch,icon:coffee}"
}
```
[[images/widget-room-view-3.png]]

###### 3x1 size
```
Frame label="Backyard {widget:room,size:3x1}" {
  Image url="http://localhost/images/backyard.jpeg" label="{item:photo}"
  Switch item=Lights_Backyard label="{item:lights}"
  Switch item=Sensor_Motion_Backyard label="{item:motion}"
  Switch item=Weather_Home_Temperature label="{item:temperature}"
}
```
[[images/widget-room-view-4.png]]
