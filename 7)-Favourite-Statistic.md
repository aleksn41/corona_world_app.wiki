### The Favourite Statistic allows you to see all favourite entries of [History Statistic](https://github.com/aleksn41/corona_world_app/wiki/8\)-History-Statistic)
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
    - The Adapter gets the entries from the [StatisticCallDataManager](https://github.com/aleksn41/corona_world_app/wiki/StatisticCallDataManager-(Technical-Implementation))
    - Based on the Functionality of the [StatisticCallDataManager](https://github.com/aleksn41/corona_world_app/wiki/StatisticCallDataManager-(Technical-Implementation)), the Adapter implements a blacklist for items that should be deleted but are not
    - When the user clicks an item, navigation takes him to the corresponding Statistic
    - When the User long clicks an item, an Actionmode is triggered that allows the user to interact with the selected item(s)
    - When the Actionmode is activated, the clicking of an item selects the item, instead of going to the statistic
    - When the user deletes or toggles the favourite mark, the information is send to the [StatisticCallDataManager](https://github.com/aleksn41/corona_world_app/wiki/StatisticCallDataManager-(Technical-Implementation)) to handle 

**Note that this implementation is almost the same as the [History Statistic](https://github.com/aleksn41/corona_world_app/wiki/8\)-History-Statistic) since their only difference is the data displayed in the RecyclerView**
## Made by
Aleksandr Stankoski
 
