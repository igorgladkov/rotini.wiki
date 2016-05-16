## Configuration
<dl>
  <dt>Type</dt>
  <dd>scene</dd>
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
        <td><i>default</i></td>
        <td>Selection</td>
        <td>
          Number<br />
          String<br />
          Switch
        </td>
        <td>Yes (unless separate switch items are used)</td>
      </tr>
      <tr>
        <td><i>default</i></td>
        <td>Switch</td>
        <td>Switch</td>
        <td>2-5 switch items required, unless selection item is used</td>
      </tr>
      <tr>
        <td>pin</td>
        <td>Text</td>
        <td>String</td>
        <td>No</td>
      </tr>
      <tr>
        <td colspan="4">additional info about [[Widget PIN Security]]</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>2x1 (adjusted based on the number of options)</dd>
  <dt>Additional sizes</dt>
  <dd>1x1</dd>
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

##### Default size
```
Frame label="Home Theater {widget:scene}" {
  Selection item=Harmony_Activity mappings=[
    "TV"="TV {icon:tv}",
    "Blu-ray Player"="Blu-ray {icon:playstation}",
    "PowerOff"="OFF {icon:switch}",
    "Nexus"="Nexus {icon:gamepad}",
    "Chromecast"="Chromecast {icon:cast}"
  ]
}
```
[[images/widget-scene-1.png]]

##### Switch items
```
Frame label="Home Theater {widget:scene}" {
  Switch item=Harmony_TV label="{icon:tv}"
  Switch item=Harmony_Off label="{icon:switch}"
  Switch item=Harmony_Bluray label="{icon:playstation}"
}
```
[[images/widget-scene-2.png]]

##### Protected
```
Frame label="Alarm {widget:scene,protected:true}" {
  Selection item=Alarm_House mappings=[
    armed="Armed {icon:lock}",
    disarmed="Disarmed {icon:unlock}"
  ]
}
```
[[images/widget-scene-3.png]]

##### PIN security
```
Frame label="Alarm {widget:scene}" {
  Selection item=Alarm_House mappings=[
    armed="Armed {icon:lock}",
    disarmed="Disarmed {icon:unlock}"
  ]
  Text label="{item:pin} [A6xnQhbz4Vx2HuGl4lXwZ5U2I8iziLRFnhP5eNfIRvQ]"
}
```
[[images/widget-scene-3.png]]