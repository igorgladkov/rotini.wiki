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
        <td>play-pause</td>
        <td>Switch</td>
        <td>Switch</td>
        <td>Yes</td>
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
```
Frame label="{widget:music,size:fill}" {
  Text item=Sonos_Track label="{item:track}"
  Text item=Sonos_Album label="{item:album}"
  Text item=Sonos_Artist label="{item:artist}"
  Text item=Sonos_Cover label="{item:cover}"
  Switch item=Sonos_Play_Pause label="{item:play-pause}"
  Switch item=Sonos_Skip_Next label="{item:skip-next}"
  Switch item=Sonos_Skip_Previous label="{item:skip-previous}"
  Setpoint item=Sonos_Volume label="{item:volume}"
  Switch item=Sonos_Mute label="{item:mute}"
}
```
[[images/widget-music-fill.png]]

```
Frame label="{widget:music,size:2x1}" {
  Text item=Sonos_Track label="{item:track}"
  Text item=Sonos_Album label="{item:album}"
  Text item=Sonos_Artist label="{item:artist}"
  Switch item=Sonos_Play_Pause label="{item:play-pause}"
  Switch item=Sonos_Skip_Next label="{item:skip-next}"
  Setpoint item=Sonos_Volume label="{item:volume}"
  Switch item=Sonos_Mute label="{item:mute}"
}
```
[[images/widget-music-2x1.png]]

## Extras
#### Album cover
This is an example of how to retrieve album cover based on artist and album from Spotify API:
```
import java.net.URLEncoder

rule "Album Cover"
when
  Item Sonos_Artist changed or
  Item Sonos_Album changed
then
  var requestUrl = String::format("https://api.spotify.com/v1/search?type=album&q=%s+%s",
    URLEncoder::encode(Sonos_Artist.state.toString, "UTF-8"),
    URLEncoder::encode(Sonos_Album.state.toString, "UTF-8")
  )
  
  var responseJson = sendHttpGetRequest(requestUrl)
  var String coverUri = transform("JSONPATH", "$.albums.items[0].images[0].url", responseJson)
  
  // check for errors by comparing the transform output to the responseJson
  if (!coverUri.equals(responseJson)) {
    Sonos_Cover.postUpdate(coverUri)
  }
  else {
    Sonos_Cover.postUpdate("")
  }
end
```