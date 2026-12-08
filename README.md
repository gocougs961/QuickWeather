# Quick Weather
Get a quick view of the local weather:

## Project Description
A lot of weather applications or pages show loads of data or are unnecessarily complicated to use (or full of ads). This app is intended to show the for the local conditions with a minimum of configuration and a very specific set of data to display.

1. Current conditions, temperature, dew point, wind speed and direction, and precipitation
2. 10 Day forecast - a 10 day outlook forecast showing high and low temperatures, dew point, wind speed and direction, and chance of rain or snow
3. Local area radar image showing levels of precipitation.

## Front-End Plan
The front end will have three tiles (current, 10-day, and radar). If the screen size allows it, all three will be visible on the page. For small screens, the user will be able to "slide" between the tiles (not just scrolling, but "swiping" left and right to switch between the tiles)

The user will have the ability to manually enter a location or use the device location (if available) as the location to use for the weather.

All configuration data for this application will be stored in browser cookies.

## Back-End Plan
The back-end will retrieve the weather data from the National Weather Service. There will be no data for this app hosted in the cloud.
