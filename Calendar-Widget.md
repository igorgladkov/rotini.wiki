## Configuration
<dl>
  <dt>Type</dt>
  <dd>calendar</dd>
  <dt>Items</dt>
  <dd>
    <table>
      <tr>
        <th>Type</th>
        <th>Element</th>
        <th>Item</th>
      </tr>
      <tr>
        <td>event1-title</td>
        <td>Text</td>
        <td>String</td>
      </tr>
      <tr>
        <td>event1-location</td>
        <td>Text</td>
        <td>String</td>
      </tr>
      <tr>
        <td>event1-start-time</td>
        <td>Text</td>
        <td>DateTime</td>
      </tr>
      <tr>
        <td>event1-end-time</td>
        <td>Text</td>
        <td>DateTime</td>
      </tr>
      <tr>
        <td colspan="3">the same for all other events (event1, event2, and so on)</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>2x3</dd>
  <dt>Additional sizes</dt>
  <dd>
    2x2<br />
    3x2<br />
    3x3
  </dd>
</dl>

### Additional notes
* An event is shown as all-day when both start and end date are at midnight. All-day events that span more than one day, shown as all-day for each of those days.

## Examples
```
Frame label="{widget:calendar}" {
  Text item=Calendar_Igor_Event1 label="{item:event1-title}"
  Text item=Calendar_Igor_Place1 label="{item:event1-location}"
  Text item=Calendar_Igor_Start_Time1 label="{item:event1-start-time}"
  Text item=Calendar_Igor_End_Time1 label="{item:event1-end-time}"
  Text item=Calendar_Igor_Event2 label="{item:event2-title}"
  Text item=Calendar_Igor_Place2 label="{item:event2-location}"
  Text item=Calendar_Igor_Start_Time2 label="{item:event2-start-time}"
  Text item=Calendar_Igor_End_Time2 label="{item:event2-end-time}"
  Text item=Calendar_Igor_Event3 label="{item:event3-title}"
  Text item=Calendar_Igor_Place3 label="{item:event3-location}"
  Text item=Calendar_Igor_Start_Time3 label="{item:event3-start-time}"
  Text item=Calendar_Igor_End_Time3 label="{item:event3-end-time}"
  Text item=Calendar_Igor_Event4 label="{item:event4-title}"
  Text item=Calendar_Igor_Place4 label="{item:event4-location}"
  Text item=Calendar_Igor_Start_Time4 label="{item:event4-start-time}"
  Text item=Calendar_Igor_End_Time4 label="{item:event4-end-time}"
  Text item=Calendar_Igor_Event5 label="{item:event5-title}"
  Text item=Calendar_Igor_Place5 label="{item:event5-location}"
  Text item=Calendar_Igor_Start_Time5 label="{item:event5-start-time}"
  Text item=Calendar_Igor_End_Time5 label="{item:event5-end-time}"
  Text item=Calendar_Igor_Event6 label="{item:event6-title}"
  Text item=Calendar_Igor_Place6 label="{item:event6-location}"
  Text item=Calendar_Igor_Start_Time6 label="{item:event6-start-time}"
  Text item=Calendar_Igor_End_Time6 label="{item:event6-end-time}"
}
```
[[images/widget-calendar-1.png]]