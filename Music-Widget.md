## Configuration
<dl>
  <dt>Type</dt>
  <dd>music</dd>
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
        <td>track</td>
        <td>Text</td>
        <td>String</td>
        <td>Yes</td>
      </tr>
      <tr>
        <td>album</td>
        <td>Text</td>
        <td>String</td>
        <td>No</td>
      </tr>
      <tr>
        <td>artist</td>
        <td>Text</td>
        <td>String</td>
        <td>No</td>
      </tr>
      <tr>
        <td>cover</td>
        <td>Text</td>
        <td>String</td>
        <td>No (use only for custom images)</td>
      </tr>
      <tr>
        <td>control</td>
        <td>Default</td>
        <td>Player</td>
        <td>Yes (OpenHAB 2)</td>
      </tr>
      <tr>
        <td>play-pause</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>Yes (OpenHAB 1)</td>
      </tr>
      <tr>
        <td>skip-next</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
      </tr>
      <tr>
        <td>skip-previous</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
      </tr>
      <tr>
        <td>volume</td>
        <td>Setpoint</td>
        <td>Number</td>
        <td>No (unless mute is used)</td>
      </tr>
      <tr>
        <td>mute</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>No</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>2x3</dd>
  <dt>Additional sizes</dt>
  <dd>
    fill<br />
    2x1<br />
    2x2<br />
    3x1<br />
    3x2<br />
    3x3
  </dd>
</dl>

## Examples

##### Default size, custom cover
```
Frame label="{widget:music,size:fill}" {
  Text item=Music_Track label="{item:track}"
  Text item=Music_Album label="{item:album}"
  Text item=Music_Artist label="{item:artist}"
  Text item=Music_Cover label="{item:cover}"
  Switch item=Music_Play_Pause label="{item:play-pause}"
  Switch item=Music_Skip_Next label="{item:skip-next}"
  Switch item=Music_Skip_Previous label="{item:skip-previous}"
  Setpoint item=Music_Volume label="{item:volume}"
  Switch item=Music_Mute label="{item:mute}"
}
```
[[images/widget-music-fill.png]]

##### 2x1 size, using _control_ item
```
Frame label="{widget:music,size:2x1}" {
  Text item=Music_Track label="{item:track}"
  Text item=Music_Album label="{item:album}"
  Text item=Music_Artist label="{item:artist}"
  Default item=Music_Control label="{item:control}"
  Setpoint item=Music_Volume label="{item:volume}"
  Switch item=Music_Mute label="{item:mute}"
}
```
[[images/widget-music-2x1.png]]