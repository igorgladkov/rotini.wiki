## Configuration
<dl>
  <dt>Type</dt>
  <dd>
    button
  </dd>
  <dt>Items</dt>
  <dd>
    <table>
    <table>
      <tr>
        <th>Type</th>
        <th>Element</th>
        <th>Item</th>
        <th>Required</th>
      </tr>
      <tr>
        <td><i>default</i></td>
        <td>Switch</td>
        <td><i>Any</i></td>
        <td>Yes</td>
      </tr>
      <tr>
        <td>pin (<a href="Widget-PIN-Security">info</a>)</td>
        <td>Text</td>
        <td>String</td>
        <td>No</td>
      </tr>
    </table>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>1x1</dd>
  <dt>Additional sizes</dt>
  <dd>None</dd>
</dl>

## Examples

##### ON command, no icon
```
Frame label="All Lights {widget:button}" {
  Switch item=Lights_Ambient mappings=[
    ON="Prepare for movies"
  ]
}
```
[[images/widget-button-1.png]]

##### OFF command, no icon
```
Frame label="All Lights {widget:button}" {
  Switch item=Lights mappings=[
    OFF="Turn off"
  ]
}
```
[[images/widget-button-2.png]]

##### ON command, icon
```
Frame label="TV {widget:button,icon:tv}" {
  Switch item=TV mappings=[
    ON="Turn on"
  ]
}
```
[[images/widget-button-3.png]]

##### Custom command, icon
```
Frame label="TV {widget:button,icon:tv}" {
  Switch item=TV_Channel mappings=[
    56="CNN"
  ]
}
```
[[images/widget-button-4.png]]

##### PIN secured
```
Frame label="All Lights {widget:button}" {
  Switch item=Lights mappings=[
    OFF="Turn off"
  ]
  Text label="{item:pin} [A6xnQhbz4Vx2HuGl4lXwZ5U2I8iziLRFnhP5eNfIRvQ]"
}
```
[[images/widget-button-2.png]]