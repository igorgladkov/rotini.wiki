#### Clock
```
Frame label="{widget:clock}"
```

#### Voice Command
```
Frame label="{widget:voice-command}"
```

#### Weather (still in development, will change)
```
Frame label="Outside {widget:weather}" {
  Text label="{item:condition} [cloudy-partly]"
  Text item=Weather_Home_Condition label="{item:condition-summary}"
  Text item=Weather_Home_Temperature label="{item:temperature}"
  Text item=Weather_Home_Temperature label="{item:temperature-high}"
  Text item=Weather_Home_Temperature label="{item:temperature-low}"
  Text item=Weather_Home_Humidity label="{item:humidity}"
  Text item=Weather_Home_Wind label="{item:wind}"
}
```
```
Frame label="Outside {widget:weather-vertical}" {
  Text label="{item:condition} [cloudy-partly]"
  Text item=Weather_Home_Condition label="{item:condition-summary}"
  Text item=Weather_Home_Temperature label="{item:temperature}"
  Text item=Weather_Home_Temperature label="{item:temperature-high}"
  Text item=Weather_Home_Temperature label="{item:temperature-low}"
  Text item=Weather_Home_Humidity label="{item:humidity}"
  Text item=Weather_Home_Wind label="{item:wind}"
}
```