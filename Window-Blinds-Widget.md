## Configuration
<dl>
  <dt>Type</dt>
  <dd>window-blinds</dd>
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
        <td><i>default</i></td>
        <td>Text</td>
        <td>Rollershutter</td>
        <td>Yes or switch item</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td><i>default</i></td>
        <td>Switch</td>
        <td>Switch</td>
        <td>Yes or roller-shutter item</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td><i>default</i></td>
        <td>Text</td>
        <td>Contact</td>
        <td>No</td>
        <td>inverted: <i>boolean</i></td>
      </tr>
      <tr>
        <td>pin (<a href="Widget-PIN-Security">info</a>)</td>
        <td>Text</td>
        <td>String</td>
        <td>No</td>
        <td></td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>1x1</dd>
  <dt>Additional sizes</dt>
  <dd>None</dd>
  <dt>Optional configs</dt>
  <dd>
    <table>
      <tr>
        <th>Config</th>
        <th>Values</th>
      </tr>
      <tr>
        <td>protected</td>
        <td>true/false</td>
      </tr>
    </table>
  </dd>
</dl>

## Examples

#### Roller shutter item
Shown in progress until roller shutter state is updated and matching target state
###### example.sitemap
```
Frame label="Blinds {widget:window-blinds}" {
  Text item=Shutter_Blinds_Living_Room
}
```
###### example.items
```
Rollershutter Shutter_Blinds_Living_Room {
  zwave="11"
}
```
[[images/widget-window-blinds-1.png]]

#### Contact item as state
Shown in progress until contact state is updated and matching switch target state
###### example.sitemap
```
Frame label="Blinds {widget:window-blinds}" {
  Switch item=Switch_Blinds_Living_Room
  Text item=Sensor_Blinds_Living_Room
}
```
###### example.items
```
Switch Switch_Blinds_Living_Room {
  zwave="11"
}

Contact Sensor_Blinds_Living_Room {
  zwave="11:command=sensor_binary,respond_to_basic=true"
}
```
[[images/widget-window-blinds-2.png]]

#### Manual update switch item
Shown in progress until state is updated
###### example.sitemap
```
Frame label="Blinds {widget:window-blinds}" {
  Switch item=Switch_Blinds_Living_Room
}
```
###### example.items
```
Switch Switch_Blinds_Living_Room {
  zwave="11", autoupdate="false"
}
```
[[images/widget-window-blinds-3.png]]

#### Inverted state
###### example.sitemap
```
Frame label="Blinds {widget:window-blinds}" {
  Text item=Shutter_Blinds_Living_Room label="{inverted:true}"
}
```
###### example.items
```
Rollershutter Shutter_Blinds_Living_Room {
  zwave="11"
}
```

#### Protected
###### example.sitemap
```
Frame label="Blinds {widget:window-blinds,protected:true}" {
  Text item=Shutter_Blinds_Living_Room
}
```
###### example.items
```
Rollershutter Shutter_Blinds_Living_Room {
  zwave="11"
}
```

#### PIN secured
###### example.sitemap
```
Frame label="Blinds {widget:window-blinds,protected:true}" {
  Text item=Shutter_Blinds_Living_Room
  Text label="{item:pin} [A6xnQhbz4Vx2HuGl4lXwZ5U2I8iziLRFnhP5eNfIRvQ]"
}
```
###### example.items
```
Rollershutter Shutter_Blinds_Living_Room {
  zwave="11"
}
```