### The World Map displays a map of all countries and their respective corona data
(This is the start screen of the app)
## Functionality
- Click on the according icon in the navigation bar (World logo)
- Wait until the loading has finished
- The displayed map is zoomable, movable and clickable (Drag up or click the BottomSheet for more info about the currently selected country)
- In the BottomSheet, click on the button "GO TO STATISTICS" to be rerouted to a live data statistic for the selected country
- The summary for the whole World is displayed in the top right corner

## Features
- The World Map has it's own cache, which means once it has loaded the loading time will be significantly shorter
- If the cache is too old it is automatically replaced with new data (maximum age is 15 minutes)
- Every country has it's own detailed data displayed in the BottomSheet and a button that reroutes the user for a quick overview in a pie chart

## Technical Details
- ### Layout
  - The map is displayed using the javascript library [Google Charts](https://developers.google.com/chart) in an Android WebView (the selection event is also catched in javascript and then passed down to Java via a JavaScriptInterface)
  - The BottomSheet is a Android BottomSheetView that can be expanded all the way to the top of the screen
  - The summary box is a sticky TextView with background

- ### Implementation
  - The data for the map is gotten by the MapViewModel supporting both maps (it uses the [APIManager](https://github.com/aleksn41/corona_world_app/wiki/API-Handling) class in the background)
  - In the event of an Exception the error is catched and properly displayed (in case it was unexpected a generic UNEXPECTED_ERROR is displayed)
  - If the user selects a state this is registered by the listener in the WebView-JavaScript and the passed down as an ISOCountry to the Java code which then sets the BottomSheetView's data
  
### Note that the technical details are largely similar to the [Germany Map](https://github.com/aleksn41/corona_world_app/wiki/4\)-Germany-Map-(beta)) as they use the same super fragment only with small differences in the final implementation.
## Made by
- Thomas Meier (Logic, Webview and Navigation)
- Aleksandr Stankoski (BottomSheetView, Layout, Summary Box)