## Configuration
<dl>
  <dt>Type</dt>
  <dd>camera</dd>
  <dt>Items</dt>
  <dd>
    <table>
      <tr>
        <th>Element</th>
        <th>Item</th>
        <th>Required</th>
      </tr>
      <tr valign="top">
        <td>
          Image<br />
          Video
        </td>
        <td>None</td>
        <td>Yes</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>3x2</dd>
  <dt>Additional sizes</dt>
  <dd>Any size</dd>
</dl>

## Examples

##### Image, 10s refresh
```
Frame label="Backyard {widget:camera}" {
  Image url="http://192.168.1.1/backyard.jpg" refresh=10000
}
```

##### MJPEG stream
```
Frame label="Backyard {widget:camera}" {
  Video url="http://192.168.1.1/backyard.cgi" encoding="mjpeg"
}
```