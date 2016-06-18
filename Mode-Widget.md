## Configuration
<dl>
  <dt>Type</dt>
  <dd>mode</dd>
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
  <dd>2x2</dd>
</dl>

## Examples

##### Default size
```
Frame label="{widget:mode}" {
  Selection item=Mode_House label="{icon:home}" mappings=[
    awake="Awake",
    vacant="Vacant",
    sleep="Sleep"
  ]
}
```
[[images/widget-mode-1.png]]

##### Spinner
```
Frame label="{widget:mode,spinner:true}" {
  Selection item=Mode_House mappings=[
    armed="Armed {icon:lock}",
    home="At home {icon:home}",
    disarmed="Disarmed {icon:unlock}"
  ]
}
```
[[images/widget-mode-5.png]]

##### Specific icons
```
Frame label="{widget:mode}" {
  Selection item=Mode_House mappings=[
    armed="Armed {icon:lock}",
    home="At home {icon:home}",
    disarmed="Disarmed {icon:unlock}"
  ]
}
```
[[images/widget-mode-2.png]]

##### PIN security
```
Frame label="{widget:mode}" {
  Selection item=Mode_House mappings=[
    armed="Armed {icon:secure}",
    home="At home {icon:home}",
    disarmed="Disarmed {icon:unsecure}"
  ]
  Text label="{item:pin} [A6xnQhbz4Vx2HuGl4lXwZ5U2I8iziLRFnhP5eNfIRvQ]"
}
```
[[images/widget-mode-3.png]]

##### 2x2 size
```
Frame label="{widget:mode,size:2x2}" {
  Selection item=Mode_House mappings=[
    armed="Armed {icon:secure}",
    home="At home {icon:home}",
    disarmed="Disarmed {icon:unsecure}"
  ]
}
```
[[images/widget-mode-4.png]]
