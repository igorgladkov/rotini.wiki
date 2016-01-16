## Configuration
<dl>
  <dt>Type</dt>
  <dd>switch</dd>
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
Frame label="Bedroom Fan {widget:switch}" icon="fan" {
  Switch item=Fan_Bedroom
}
```
[[images/widget-switch.png]]

#####
```
Frame label="Router Outlet {widget:switch,protected:true}" icon="outlet" {
  Switch item=Outlet_Router
}
```
[[images/widget-outlet-on.png]]
[[images/widget-switch-cancel.png]]