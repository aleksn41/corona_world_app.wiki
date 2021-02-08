### The Statistic Chooser is used in order to create a custom Statistic
## Functionality
- Choose up to 10 Countries
- Choose one or many Criteria
- Choose a Chart Type (Bar, Line and Pie-Charts are supported)
- Pick a custom time Range for which the Statistic is to be made

## Features
- Automatic completion when choosing a Country/Criteria/Chart-Type (pressing enter automatically chooses the first entry of possible entries)
- Warning user if he did not fill out all entries, tries to autocomplete an invalid query or when he has reached the limit on chooseable items
- User selection is saved when the User navigates to a Statistic and wants to adjust a small thing in the chooser
- Disallow certain combinations to be made, since the API does not support all combinations

## Technical Details
- ### Layout
    - The Statistic Chooser uses a Scrollview in order to ensure that everything can be selected
    - Countries/Criteria/Chart-Type are chosen in a AutoCompleteTextView
    - The selected Items are displayed in a ChipGroup in order to give the user a simple Overview of the selected items
    - The Date Range is selected by choosing a Start Date and a End Date in two seperate DatePickers
    - A Floating Button is used to create the Statistic
    - If the View is Scrollable, the Floating Button only expands when the user reached the bottom to indicate that the user should only press the Button when the selection is finished
- ### Implementation
    - Every Chooser uses a Filterable Adapter in order to Filter using the query
    - A limit on choosable items is enforced by each Adapter
    - The AutoCompleteTextView autocompletes the current query, if the user presses enter and atleast one entry is displayed in the dropdown menu
    - A Rule System enforces a rule if a certain condition is met. The Rule System is bound to every Adapter to gain information about the current selection
    - Every time a new item is selected or a old item is deleted, the Rule System checks if the rule needs to be applied
    - The Rule System then limits the users ability to pick certain items (by changing the limit of a certain item or disallowing to pick a time range)
## Made by
Aleksandr Stankoski
 
