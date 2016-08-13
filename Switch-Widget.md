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

#### Default size
###### demo.sitemap
```
Frame label="Bedroom Fan {widget:switch,icon:fan}" {
  Switch item=Fan_Bedroom
}
```
[[images/widget-switch.png]]

#### Protected
###### demo.sitemap
```
Frame label="Router Outlet {widget:switch,protected:true,icon:outlet}" {
  Switch item=Outlet_Router
}
```
[[images/widget-outlet-on.png]]
[[images/widget-switch-cancel.png]]


#### Contact item as state
###### demo.sitemap
```
Frame label="Sliding Doors {widget:switch,icon:door}" {
  Switch item=Door_Patio
  Text item=Door_Patio_Sensor
}
```
###### demo.items
```
Switch Door_Patio

Contact Sensor_Door_Patio {
  zwave="11:command=sensor_binary,respond_to_basic=true"
}
```
[[images/widget-switch-1.png]]
[[images/widget-switch-2.png]]

#### PIN secured
###### demo.sitemap
```
Frame label="Router {widget:switch,icon:outlet}" {
  Switch item=Outlet_Router
  Text label="{item:pin} [A6xnQhbz4Vx2HuGl4lXwZ5U2I8iziLRFnhP5eNfIRvQ]"
}
```