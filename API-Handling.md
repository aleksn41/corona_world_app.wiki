### The API Handling is needed to support all features of the app with their respective data
## Functionality
- Can get the whole World's, Germany's and any country's live corona and population data
- Can get past data for most countries (the [API](https://documenter.getpostman.com/view/10808728/SzS8rjbc#00030720-fae3-4c72-8aea-ad01ba17adf8) used to get this supports about 200 countries)
- Saves all important constants and variables related to API-Calls and Cache

## Features
- The main feature of the API Handling is that it can call an API, interprete the result and then pass the parsed data to the according ViewModel (or throw an Exception if needed)
- The API Handling also uses async calls to decrease loading/waiting time whenever possible

## Technical Details
- ### Layout
    NONE
- ### Implementation
   - At the heart of API Handling is the APIManger which controls all calls and returns from different APIs
   - The APIManager also saves all the important constants and variables (e.g. cache enabled)
   - All API-returns run through a parsing process and are mapped accordingly (if necessary)
   - After parsing and mapping the data is filled into a DTO (Country / TimeFramedCountry) and then returned to where it is needed

## Made by
Thomas Meier
 
