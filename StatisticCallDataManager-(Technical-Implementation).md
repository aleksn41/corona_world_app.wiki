### The StatisticCallDataManager is used to manage the saving of the Statistics made by the User (StatisticCall)
## Functionality
- Reading StatisticCall from a file (async in Chunks)
- Adding and Deleting StatisticCall
- Marking/unmarking StatisticCall as favourite
- Saving Data to a File (async)

## Features
- Uses a session mechanism, in which saving resets the session
- Session mechanism is used to not always save when a change is made, but to only save when the user exits the Fragment
- Async saving/reading to improve UI loading time
- Locks to ensure async operation are made safely

## Technical Details
- ### Implementation
    - There are two Files used by the StatisticCallDataManager:
        - history.txt (file where the StatisticCall entries are saved in an encoded format using Enum64BitEncoder)
        - fav_indices.txt (file that points to the favourite entries in history.txt)
    
    - Every time more favourite or history data is requested, the entries are read from these files in chunks.
    - When entries are changed, the data is changed inside the StatisticCallDataManager but not in the Files.
    - The Files are only updated, once a Session is finished (the SaveSession function is called).
    - In a Session, all deleted items are not deleted but only marked as deleted, meaning they still exist in the DataManager but are blacklisted.
    - When favourite entries are read, history data is read up until the last favourite entry that is supposed to loaded is in the history data
## Made by
Aleksandr Stankoski
 
