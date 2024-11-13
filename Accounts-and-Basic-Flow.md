# **Core Flow**
The core idea behind the flow of the application is to carry you past a sign in screen into a main hub location. From this hub you can select other tabs, such as settings or card uploading, and move to those pages. The basis behind our account system is Firebase due to it's compatibility with Expo React Native, what we built this app on.

## **Account Creation and Logging in**
To create an account, you will enter an email and password, then press "Register". To sign in, do the same as you would to register, but you press the "Login" button instead. Once signed in, you will be able to access trades, messages, and account options. The user is required to login to move forward to the home page, and will have to log out to get back to the login/registration screen. Logging in is persistent across sessions, for user convenience.

## **Account Editing**
Account information can be edited in the [Account Settings](https://github.com/mjl036/Tradr/wiki/Account-Settings) page. The information you can edit includes your Profile Picture, Username, and Email. You will also be able to view an account rating based on trades and reports, as well as the number of successful trades your account has made.