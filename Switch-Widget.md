## Configuration
<dl>
  <dt>Type</dt>
  <dd>switch</dd>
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

##### PIN secured
```
Frame label="Router {widget:switch}" icon="outlet" {
  Switch item=Outlet_Router
  Text label="{item:pin} [A6xnQhbz4Vx2HuGl4lXwZ5U2I8iziLRFnhP5eNfIRvQ]"
}
```