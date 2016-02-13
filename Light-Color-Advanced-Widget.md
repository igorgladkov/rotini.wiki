## Configuration
<dl>
  <dt>Type</dt>
  <dd>light-color-advanced</dd>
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
        <td>Colorpicker</td>
        <td>Color</td>
        <td>Yes</td>
      </tr>
      <tr>
        <td>preset1</td>
        <td>Colorpicker or Text</td>
        <td>Color</td>
        <td>No</td>
      </tr>
      <tr>
        <td>preset2</td>
        <td>Colorpicker or Text</td>
        <td>Color</td>
        <td>No</td>
      </tr>
      <tr>
        <td>preset3</td>
        <td>Colorpicker or Text</td>
        <td>Color</td>
        <td>No</td>
      </tr>
      <tr>
        <td>preset4</td>
        <td>Colorpicker or Text</td>
        <td>Color</td>
        <td>No</td>
      </tr>
      <tr>
        <td>preset5</td>
        <td>Colorpicker or Text</td>
        <td>Color</td>
        <td>No</td>
      </tr>
      <tr>
        <td>preset6</td>
        <td>Colorpicker or Text</td>
        <td>Color</td>
        <td>No</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>2x1</dd>
  <dt>Additional sizes</dt>
  <dd>None</dd>
</dl>

### Additional notes
* Presets are defined with HSB color values
* Ability to edit presets from the app will be coming in the future
* Color item used in this widget should not be persisted with rrd4j (see: [#35](../issues/35))

## Examples

##### Default presets
```
Frame label="Living Room {widget:light-color-advanced}" {
  Colorpicker item=Light_Color_Living_Room
}
```
[[images/widget-light-color-advanced-1.png]]

##### Fixed presets (placeholder captions)
```
Frame label="Living Room {widget:light-color-advanced}" {
  Colorpicker item=Light_Color_Living_Room
  Text label="{item:preset1} [185.1,13.7,100]"
  Text label="{item:preset2} [185.9,16.1,100]"
  Text label="{item:preset3} [44.6,32.2,100]"
  Text label="{item:preset4} [44.7,43.1,100]"
  Text label="{item:preset5} [7.1,82.5,40.4]"
}
```
[[images/widget-light-color-advanced-2.png]]

##### Dynamic presets (custom captions)
```
Frame label="Living Room {widget:light-color-advanced}" {
  Colorpicker item=Light_Color_Living_Room
  Colorpicker item=Color_Preset_Focus label="Focus {item:preset1}"
  Colorpicker item=Color_Preset_Energize label="Energize {item:preset2}"
  Colorpicker item=Color_Preset_Reading label="Reading {item:preset3}"
  Colorpicker item=Color_Preset_Relax label="Relax {item:preset4}"
  Colorpicker item=Color_Preset_Cinema label="Movie {item:preset5}"
}
```
[[images/widget-light-color-advanced-3.png]]