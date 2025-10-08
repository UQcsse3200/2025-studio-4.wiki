# Book Test Plan

In order to ensure the book feature (including `BookComponent`, `MainBookDisplay`, and `BookDisplay`) and the game run safely, we will validate the following:

## Unit testing
### `BookComponentTest`
- Verify that `EnemyConfig`, `TowerConfig` successfully load information from their respective JSON files.
- Verify that `getTitle` returns the correct title corresponding to each `BookComponent`.  
- Verify that `getDecks` returns the correct list of `DeckComponent` instances associated with the corresponding `BookComponent`.    

## Behavioral testing

### **Deck selection**
- Ensure selecting a deck in `BookDisplay` triggers the correct `changeData` event.  
- Ensure the right panel displays the correct stats (image, name, lore, and other stats) for the selected deck.  
- Tested via **visual validation** in gameplay.

### **UI rendering**
- Verify that images, labels, and stats render correctly in the right part of game screen.  

## Testing Videos
### Go to enemy book and select an enemy deck to see the stats updates in the right side of the book 
Link: https://youtu.be/mCPXeTvQsAE
&nbsp;

&nbsp;
[![](https://img.youtube.com/vi/mCPXeTvQsAE/0.jpg)](https://youtu.be/mCPXeTvQsAE)

### Go to currency book and select a currency deck to see the stats updates in the right side of the book 
Link: https://youtu.be/vsgubQj4W0k
&nbsp;

&nbsp;
[![](https://img.youtube.com/vi/vsgubQj4W0k/0.jpg)](https://youtu.be/vsgubQj4W0k)

### Go to tower book and select a tower deck to see the stats updates in the right side of the book 
Link: https://youtu.be/KjzHopd5esQ
&nbsp;

&nbsp;

[![](https://img.youtube.com/vi/KjzHopd5esQ/0.jpg)](https://youtu.be/KjzHopd5esQ)


