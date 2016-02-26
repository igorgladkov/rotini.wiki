## Configuration
<dl>
  <dt>Type</dt>
  <dd>
    button-on<br />
    button-off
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
        <td>Switch</td>
        <td>Yes</td>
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
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>1x1</dd>
  <dt>Additional sizes</dt>
  <dd>None</dd>
</dl>

## Examples
```
Frame label="Bedroom Lights {widget:button-on}" {
  Switch item=Lights_Bedroom
}
```

```
Frame label="All Lights {widget:button-off}" {
  Switch item=Lights
}
```

```
Frame label="Living Room {widget:button-on}" {
  Switch item=Button_Living_Room_Movies label="[Prepare for movies]"
}
```

```
Frame label="{widget:button-off}" {
  Switch item=Switch_TV label="[Switch off TV]"
}
```

##### PIN secured
```
Frame label="All Lights {widget:button-off}" {
  Switch item=Lights
  Text label="{item:pin} [A6xnQhbz4Vx2HuGl4lXwZ5U2I8iziLRFnhP5eNfIRvQ]"
}
```