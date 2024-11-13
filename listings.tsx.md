# LISTINGS
The Listing.tsx file is a page that allows users to upload their work to the firebase database

## Functions
### setTitleChange 
This sets the title 

### setDescriptionChange
this was originally to set the description

### pickImage 
This const was to get an image from the image library.

### DisplayCard 
sets up the object so that we can create a build the cards that are showcased on the management screen.

### DeleteCard 
removes the card from the display and from the database

### retrieveData 
gets all of the users cards that are stored in the listing backend and stores it in a cardset array for the flatlist to utilize.

### handleSubmit 
The handlesubmit is the main part of this code. It takes Title, Image, and the Description and stores it into the database. It does this by taking the image, converting it into a blob, setting the image name to Title(date) while removing spaces, and then creates a reference of the image under /images in our firebase storage. A reference to our listingRef storage is also creates under the image name. After uploading the image using uploadBytes at the storage reference, the code grabs a link to the image that is stored and creats cardData, a tuple that stores the title, description, and imageurl. it then stores the information in the database under /listings by setting cardData under the listingRef directory. It clears and resets to allow for another image and details to be input. 

handling submissions is now entirely inside a modal for creating new listings as to more centralize the listings screens with live updates

stylesheet contains all the styles utilized

the stylesheet creates information to format the page.