## Configuration
<dl>
  <dt>Type</dt>
  <dd>image</dd>
  <dt>Items</dt>
  <dd>
    <table>
      <tr>
        <th>Element</th>
        <th>Item</th>
        <th>Required</th>
      </tr>
      <tr>
        <td>Image</td>
        <td><i>None</i></td>
        <td>Yes</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>2x2</dd>
  <dt>Additional sizes</dt>
  <dd>Any size</dd>
</dl>

## Examples
```
Frame label="Security cam {widget:image}" {
  Image url="http://video-monitoring.com/beachcams/oceanbeach/static/s4latest.jpg" refresh=10000
}
```