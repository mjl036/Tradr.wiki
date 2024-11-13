# Message Board
Message board showcase the card you matched with, allowing you to click on the card and view multiple options. It recieves information from the database and displays all stored matches that are visible. Currently it only displays 1 match per user on their most recently matched card due to our matching algorithm. 

## Display Card
The display card is a component that contains multiple buttons and modals, showcasing what two cards you are trading for what you would like and what the other user would like. It also stores a chat button which pulls up and accesses a chatWindow prop, sending the data to connect the user to the chat. One major issue that could not be solved is the chat window prop is not fully usable inside the modal, not allowing for messages to be sent currently. 

### Delete Match
deletes the match from both users on the backend, updating the match screen on refresh

### Accept Trade
Deletes the match from both users and prompts the user for a rating of the deal. Currently only one user can use rating due to both matches being removed from one input.

### Report
Prompts the user to enter a reason for reporting the trade/other user, then submits it to the database. Currently reports aren't handled.

### fetch card data
Gets all the card data from the database using the userID and the matchID, looking in rightswipes to grab the card that was matched and then grabbing the card data.

### Flatlist
the flatlist is the main return of the page, returning all the cards that are matched in a column manner.