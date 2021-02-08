### The Statistic shows the user a pie, bar or line chart with the data the user requested through the [Statistic Chooser](https://github.com/aleksn41/corona_world_app/wiki/5\)-Statitistic-Chooser) or the "GO TO STATISTICS" button of the [World Map](https://github.com/aleksn41/corona_world_app/wiki/3\)-World-Map)

## Functionality
- Displays a pie, bar or line chart which colors and places all labels according to the user's input
- Colors for the lines, bars and pie pieces change with the theme (dark or light)
- If an exception is thrown the user can retry the request (only possible if it makes sense to do so)
- Each chart is interactive (zoomable or spinnable)

## Features
- Charts automatically change colors with themes 
- Charts layout automatically to match the user's input (if the user makes an input that doesn't make sense (e.g a line chart with only one data entry) the chart reflects that)
- up to 50 charts are automatically cached (if cache is activated) and are available even if the user is offline (if the maximum of 50 is reached, the oldest requests are overwritten by new ones)

## Technical Details
- ### Layout
  - The Layout is largely influenced by the library [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart) which views are implemented in the statistics fragment
  - The colors, as said earlier, are set according to the current theme (bar, line and pie colors are taken from 60 differentiable colors set in the respective themes.xml file
  - If pie chart is selected the values turn into percentages (all are summed up and every value is a percentage of this sum)
  - If line or bar chart is selected with large x-Axis value-ranges (e.g. 10 countries or a large date-range) only every second value is displayed to not overlay (these can be made visible on zoom in)

- ### Implementation
  - The data for the chart is gotten by the StatisticViewModel (it uses the [APIManager](https://github.com/aleksn41/corona_world_app/wiki/API-Handling) class in the background)
  - The ViewModel also takes care of cache and formatting of the chart
  - In the event of an Exception the error is catched and properly displayed (in case it was unexpected a generic UNEXPECTED_ERROR is displayed)
  - If the user selects a very large date range (e.g. 1 year) the data displayed is taken not for every day but for reasonable intervals (for one year it would be one data entry for each month)
  - If the user selects a pie chart with a date range the percentage values are automatically the average for that range (user is informed through a message on-screen)
  
## Made by
 - Thomas Meier (Logic and Statistics style)
 - Aleksandr Stankoski (Layout)