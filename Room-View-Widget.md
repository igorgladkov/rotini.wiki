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
        <th>Config</th>
      </tr>
      <tr>
        <td>photo</td>
        <td>Image</td>
        <td><i>None</i></td>
        <td>Yes</td>
        <td></td>
      </tr>
      <tr>
        <td>switch</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td>lights</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td>fan</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td>lock</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td>sensor</td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td>door</td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td>window</td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td>motion</td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td>temperature</td>
        <td>Text</td>
        <td>Number</td>
        <td>No</td>
        <td></td>
      </tr>
      <tr>
        <td>humidity</td>
        <td>Text</td>
        <td>Number</td>
        <td>No</td>
        <td></td>
      </tr>
      <tr>
        <td>air-quality</td>
        <td>Text</td>
        <td>Number</td>
        <td>No</td>
        <td></td>
      </tr>
      <tr>
        <td>pin (<a href="Widget-PIN-Security">info</a>)</td>
        <td>Text</td>
        <td>String</td>
        <td>No</td>
        <td></td>
      </tr>
      <tr>
        <td colspan="5">Between 2 and 6 item configs could be specified depending on the size.<br />Items can be used more than once. <br />Order of items is preserved in UI.</td>
      </tr>
    </table>
  </dd>
  <dt>Embedded page</dt>
  <dd>Can contain all supported widgets. Will be auto-dismissed after 60 seconds.</dd>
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
Frame label="Kitchen {widget:room-view,size:2x1}" {
  Image url="http://localhost/images/kitchen.jpeg" label="{item:photo}"
  Switch item=Lights_Kitchen label="{item:lights}"
  Switch item=Sensor_Motion_Kitchen label="{item:motion}"
  Switch item=Switch_Coffee label="{item:switch,icon:coffee}"
}
```
[[images/widget-room-view-3.png]]

###### 3x1 size
```
Frame label="Backyard {widget:room-view,size:3x1}" {
  Image url="http://localhost/images/backyard.jpeg" label="{item:photo}"
  Switch item=Lights_Backyard label="{item:lights}"
  Switch item=Sensor_Motion_Backyard label="{item:motion}"
  Switch item=Weather_Home_Temperature label="{item:temperature}"
}
```
[[images/widget-room-view-4.png]]

###### Embedded page
```
Frame label="Living Room {widget:room-view}" {
  Image url="http://localhost/images/living-room.jpeg" label="{item:photo}"
  Switch item=Lights_Living_Room label="{item:lights}"
  Switch item=Fan_Living_Room label="{item:fan}"
  Switch item=Switch_TV label="{item:switch,icon:tv}"
  Switch item=Sensor_Motion_Living_Room label="{item:motion}"
  Switch item=Sensor_Temperature_Living_Room label="{item:temperature}"

  Text {
    Frame label="Lights {widget:light-switch}" {
      Switch item=Lights_Living_Room
    }

    Frame label="Home Theater {widget:scene}" {
      Selection item=Harmony_Activity mappings=[
        "TV"="TV {icon:tv}",
        "Blu-ray Player"="Blu-ray {icon:playstation}",
        "PowerOff"="OFF {icon:switch}",
        "Nexus"="Nexus {icon:gamepad}",
        "Chromecast"="Chromecast {icon:cast}"
      ]
    }
    
    Frame label="Usage {widget:energy}" {
      Text item=Meter_Living_Room label="{unit:W,max:1500}"
    }
    
    Frame label="Lights Color {widget:light-color}" {
      Colorpicker item=Light_Color_Living_Room
    }
    
    Frame label="Fan {widget:switch,icon:fan}" {
      Switch item=Fan_Living_Room
    }

    Frame label="Motion {widget:motion-sensor}" {
      Text item=Sensor_Motion_Living_Room
    }
    
    Frame label="Temperature {widget:temperature}" {
      Text item=Sensor_Temperature_Living_Room
    }
  }
}
```
[[images/widget-room-view-full-1.png]]
