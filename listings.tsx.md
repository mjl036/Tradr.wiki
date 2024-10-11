The Listing.tsx file is a page that allows users to upload their work to the firebase database

setTitleChange - This sets the title 
setDescriptionChange - this was originally to set the description
pickImage - This const was to get an image from the image library.

handleSubmit - The handlesubmit is the main part of this code. It takes Title, Image, and the Description and stores it into the database. It does this by taking the image, converting it into a blob, setting the image name to Title(date) while removing spaces, and then creates a reference of the image under /images in our firebase storage. A reference to our listingRef storage is also creates under the image name. After uploading the image using uploadBytes at the storage reference, the code grabs a link to the image that is stored and creats cardData, a tuple that stores the title, description, and imageurl. it then stores the information in the database under /listings by setting cardData under the listingRef directory. It clears and resets to allow for another image and details to be input. 

the return just formats the screen with 3 inputs, 1 for title, 1 for image, and 1 for description.

the stylesheet creates information to format the page.