# Chat window
a file containing the logic and components for creating and updating a chat screen

## Functions

### ChatWindow({ user, target}) 
A function that creates and returns the chat window prop connected to the desired target.

### onSend(input)
Takes the input from gifted chat and appends it to the message list, updating the back end for both the target and the user to display live chat messages.

### getMessages() 
a function to call the back end in order to update the messages, wrapped in an useEffect that listens for changes to the message list.

### setUpEmpty() 
sets up the backend with testing data to showcase it can be accessed throught the passed through values.

### return() 
Returns the gifted chat component that will be used and updated as the chat screen for communication. 
This current version is not fully functional due to issues with implementation but it is capable of acessing and updating the back end
