# Weather Graph

A web page that draws the average temperature of a city between two dates, in Celsius or Fahrenheit. Built in September 2021 with JavaScript and Chart.js.

**It no longer loads data.** It was made for version 2 of the [Meteostat](https://meteostat.net/) web API, and that address was gone when it was checked in December 2026. The code is here to read.

## The code

- `script.js` looks up a weather station for the city, gets its daily averages and draws the chart
- `config.example.js` shows where the API key goes: copy it to `config.js` and fill it in

To use it again, change the two addresses at the top of `script.js` to a weather service that works today, and adjust the code to its answers.

Amir Soleimanian
