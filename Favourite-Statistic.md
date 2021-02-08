### The Favourite Statistic allows you to see all favourite entries of History Statistic
## Functionality
- See all favourite entries
- Go to the corresponding Statistic by clicking on it
- Click on star to toggle favourite mark

## Features
- Marking of entries to delete or toggle favourite mark
- Button to instantly select all entries

## Technical Details
- ### Layout
    - The Favourite Statistic uses a RecyclerView to show the entries
    - If an entry is marked, the Actionbar will be updated with a menu to interact with the marked item(s)
    - A TextView is used to tell the user if no entries have been made
- ### Implementation
    - An Adapter controls the items shown
    - The Adapter gets the entries from the StatisticCallDataManager (see )
    - Based on the Functionality of the StatisticCallDataManager, the Adapter implements a blacklist for items that should be deleted but are not
    - When the user clicks an item, navigation takes him to the corresponding Statistic
    - When the User long clicks an item, an Actionmode is triggered that allows the user to interact with the selected item(s)
    - When the Actionmode is activated, the clicking of an item selects the item, instead of going to the statistic
    - When the user deletes or toggles the favourite mark, the information is send to the StatisticCallDataManager to handle 
## Made by
Aleksandr Stankoski
 
