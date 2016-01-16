## Configuration
<dl>
  <dt>Type</dt>
  <dd>light-switch</dd>
  <dt>Items</dt>
  <dd>
    <table>
      <tr>
        <th>Element</th>
        <th>Item</th>
        <th>Required</th>
      </tr>
      <tr>
        <td>Switch</td>
        <td>Switch</td>
        <td>Yes</td>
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
```
Frame label="Bedroom Lights {widget:light-switch}" {
  Switch item=Lights_Bedroom
}
```
[[images/widget-light-switch.png]]

#####
```
Frame label="Bedroom Lights {widget:light-switch,protected:true}" {
  Switch item=Lights_Bedroom
}
```
[[images/widget-switch-cancel.png]]