## Configuration
<dl>
  <dt>Type</dt>
  <dd>weather-forecast</dd>
  <dt>Items</dt>
  <dd>
    <table>
      <tr>
        <th>Type</th>
        <th>Element</th>
        <th>Item</th>
      </tr>
      <tr>
        <td>day0-condition</td>
        <td>Text</td>
        <td>String</td>
      </tr>
      <tr>
        <td>day0-temperature</td>
        <td>Text</td>
        <td>Number</td>
      </tr>
      <tr>
        <td>day0-temperature-high</td>
        <td>Text</td>
        <td>Number</td>
      </tr>
      <tr>
        <td>day0-temperature-low</td>
        <td>Text</td>
        <td>Number</td>
      </tr>
      <tr>
        <td colspan="3">the same for all other days (day1, day2, and so on)</td>
      </tr>
    </table>
  </dd>
  <dt>Default size</dt>
  <dd>2x1</dd>
  <dt>Additional sizes</dt>
  <dd>3x1</dd>
</dl>

### Additional notes
* Condition item expects commonId from [weather binding](https://github.com/openhab/openhab/wiki/Weather-Binding). All values are supported.
* Default size supports 3-4 forecast days, while 3x1 size supports 5-6.
* Forecast day numbers start from 0 (today) up to 5 (in 5 days).
* Either _temperature_ item or combination of _temperature-high_ and _temperature-low_ items is required for each forecast day.

## Examples

##### Default size, today + 2 days
```
Frame label="{widget:weather-forecast}" {
  Text item=Weather_Forecast_Day0_Condition label="{item:day0-condition}"
  Text item=Weather_Forecast_Day0_Temperature_High label="{item:day0-temperature-high}"
  Text item=Weather_Forecast_Day0_Temperature_Low label="{item:day0-temperature-low}"
  Text item=Weather_Forecast_Day1_Condition label="{item:day1-condition}"
  Text item=Weather_Forecast_Day1_Temperature_High label="{item:day1-temperature-high}"
  Text item=Weather_Forecast_Day1_Temperature_Low label="{item:day1-temperature-low}"
  Text item=Weather_Forecast_Day2_Condition label="{item:day2-condition}"
  Text item=Weather_Forecast_Day2_Temperature_High label="{item:day2-temperature-high}"
  Text item=Weather_Forecast_Day2_Temperature_Low label="{item:day2-temperature-low}"
}
```
[[images/widget-weather-forecast-1.png]]

##### Default size, today + 3 days, single temperature
```
Frame label="{widget:weather-forecast}" {
  Text item=Weather_Forecast_Day0_Condition label="{item:day0-condition}"
  Text item=Weather_Forecast_Day0_Temperature_High label="{item:day0-temperature}"
  Text item=Weather_Forecast_Day1_Condition label="{item:day1-condition}"
  Text item=Weather_Forecast_Day1_Temperature_High label="{item:day1-temperature}"
  Text item=Weather_Forecast_Day2_Condition label="{item:day2-condition}"
  Text item=Weather_Forecast_Day2_Temperature_High label="{item:day2-temperature}"
  Text item=Weather_Forecast_Day3_Condition label="{item:day3-condition}"
  Text item=Weather_Forecast_Day3_Temperature_High label="{item:day3-temperature}"
}
```
[[images/widget-weather-forecast-2.png]]

##### 3x1 size, today + 4 days
```
Frame label="{widget:weather-forecast}" {
  Text item=Weather_Forecast_Day0_Condition label="{item:day0-condition}"
  Text item=Weather_Forecast_Day0_Temperature_High label="{item:day0-temperature-high}"
  Text item=Weather_Forecast_Day0_Temperature_Low label="{item:day0-temperature-low}"
  Text item=Weather_Forecast_Day1_Condition label="{item:day1-condition}"
  Text item=Weather_Forecast_Day1_Temperature_High label="{item:day1-temperature-high}"
  Text item=Weather_Forecast_Day1_Temperature_Low label="{item:day1-temperature-low}"
  Text item=Weather_Forecast_Day2_Condition label="{item:day2-condition}"
  Text item=Weather_Forecast_Day2_Temperature_High label="{item:day2-temperature-high}"
  Text item=Weather_Forecast_Day2_Temperature_Low label="{item:day2-temperature-low}"
  Text item=Weather_Forecast_Day3_Condition label="{item:day3-condition}"
  Text item=Weather_Forecast_Day3_Temperature_High label="{item:day3-temperature-high}"
  Text item=Weather_Forecast_Day3_Temperature_Low label="{item:day3-temperature-low}"
  Text item=Weather_Forecast_Day4_Condition label="{item:day4-condition}"
  Text item=Weather_Forecast_Day4_Temperature_High label="{item:day4-temperature-high}"
  Text item=Weather_Forecast_Day4_Temperature_Low label="{item:day4-temperature-low}"
}
```
[[images/widget-weather-forecast-3.png]]

##### 3x1 size, 5 days
```
Frame label="{widget:weather-forecast}" {
  Text item=Weather_Forecast_Day1_Condition label="{item:day1-condition}"
  Text item=Weather_Forecast_Day1_Temperature_High label="{item:day1-temperature-high}"
  Text item=Weather_Forecast_Day1_Temperature_Low label="{item:day1-temperature-low}"
  Text item=Weather_Forecast_Day2_Condition label="{item:day2-condition}"
  Text item=Weather_Forecast_Day2_Temperature_High label="{item:day2-temperature-high}"
  Text item=Weather_Forecast_Day2_Temperature_Low label="{item:day2-temperature-low}"
  Text item=Weather_Forecast_Day3_Condition label="{item:day3-condition}"
  Text item=Weather_Forecast_Day3_Temperature_High label="{item:day3-temperature-high}"
  Text item=Weather_Forecast_Day3_Temperature_Low label="{item:day3-temperature-low}"
  Text item=Weather_Forecast_Day4_Condition label="{item:day4-condition}"
  Text item=Weather_Forecast_Day4_Temperature_High label="{item:day4-temperature-high}"
  Text item=Weather_Forecast_Day4_Temperature_Low label="{item:day4-temperature-low}"
  Text item=Weather_Forecast_Day5_Condition label="{item:day5-condition}"
  Text item=Weather_Forecast_Day5_Temperature_High label="{item:day5-temperature-high}"
  Text item=Weather_Forecast_Day5_Temperature_Low label="{item:day5-temperature-low}"
}
```
[[images/widget-weather-forecast-4.png]]

##### 3x1 size, today + 5 days, single temperature
```
Frame label="{widget:weather-forecast}" {
  Text item=Weather_Forecast_Day0_Condition label="{item:day0-condition}"
  Text item=Weather_Forecast_Day0_Temperature_High label="{item:day0-temperature}"
  Text item=Weather_Forecast_Day1_Condition label="{item:day1-condition}"
  Text item=Weather_Forecast_Day1_Temperature_High label="{item:day1-temperature}"
  Text item=Weather_Forecast_Day2_Condition label="{item:day2-condition}"
  Text item=Weather_Forecast_Day2_Temperature_High label="{item:day2-temperature}"
  Text item=Weather_Forecast_Day3_Condition label="{item:day3-condition}"
  Text item=Weather_Forecast_Day3_Temperature_High label="{item:day3-temperature}"
  Text item=Weather_Forecast_Day4_Condition label="{item:day4-condition}"
  Text item=Weather_Forecast_Day4_Temperature_High label="{item:day4-temperature}"
  Text item=Weather_Forecast_Day5_Condition label="{item:day5-condition}"
  Text item=Weather_Forecast_Day5_Temperature_High label="{item:day5-temperature}"
}
```
[[images/widget-weather-forecast-5.png]]