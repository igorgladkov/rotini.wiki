## Configuration
<dl>
  <dt>Type</dt>
  <dd>light-switch</dd>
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
        <td>Switch</td>
        <td>Switch</td>
        <td>Yes</td>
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
```
Frame label="Bedroom Lights {widget:light-switch}" {
  Switch item=Lights_Bedroom
}
```
[[images/widget-light-switch.png]]

##### PIN secured
```
Frame label="Downstairs {widget:light-switch}" {
  Switch item=Lights_First_Floor
  Text label="{item:pin} [A6xnQhbz4Vx2HuGl4lXwZ5U2I8iziLRFnhP5eNfIRvQ]"
}
```