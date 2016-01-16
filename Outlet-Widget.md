## Configuration
<dl>
  <dt>Type</dt>
  <dd>outlet</dd>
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
Frame label="Bedroom Outlet {widget:outlet}" {
  Switch item=Outlet_Bedroom
}
```
[[images/widget-outlet.png]]

#####
```
Frame label="Router Outlet {widget:outlet,protected:true}" {
  Switch item=Outlet_Router
}
```
[[images/widget-outlet-on.png]]
[[images/widget-switch-cancel.png]]