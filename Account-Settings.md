# Account settings 
This is the settings page, used to manage the user account and displays user information.

## Information
The user is shown their current username, account rating, and their total number of completed trades. Currently, neither are indicative of actual account statistics.

## Functions
### pickImage()
takes a image input from the phones storage.

### takePicture() 
utilizes the camera in order to take a picture and upload it.

### changeProfilePic()
takes all the inputs and updates the correct position in the database in order to change the users profile picture

### changeUsername()
A Function that takes the input from the relating text field and updates the storage with the new username.

### changePassword()
changepassword takes in the old and new password, utilizing this to change the accounts password and log them out to log back in.

### changeEmail()
takes the password in order to change the email of the users account

### getUserData()
gets all the user data for the header box to display the appropriate values such as trades and rating.

### handleLogout ()
Logs the user out and redirects them back to the login screen.

### return ()
Returns all the formatting for the page including the Modal inputs to change the profile picture. The profile picture is made into a clickable element allowing you to open it and change your profile picture on your account. The imputs allow you to change your username, password or change your email