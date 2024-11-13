The home.tsx file is the main page of the app housing the cards that will be displayed for trading that can be swiped on and matched with. This page holds the styling of the cards as well as the logic to display, handle the right swipes for storage and comparisons, as well as the matching functions for storage. 
## Imports
* `import { Alert, Text, StyleSheet, View, Image, ImageBackground, StatusBar, SafeAreaView , Button, Modal, TouchableOpacity } from "react-native";`
* `import { useRouter} from "expo-router";`
*`import getLocation from '../location';`
* `import Swiper from 'react-native-deck-swiper';` This is the main component for the card swiping functionality 
* `import React from 'react';`
* `import data from '../placeholderimage';` obsolete after initial testing and backend implementation 
* `import { getDatabase, ref as dbRef, onValue, update, set, get } from 'firebase/database';`
* `import { signOut, getAuth } from 'firebase/auth';`
* `import { FIREBASE_AUTH } from '@/firebase.js';`
* `import { useState, useEffect } from 'react';`
* `import listing from "./listing";`
## Functions/Variables 
* `const Card = ({ card }) => { //creates my card item that takes the card image from the url listed in data array
  return (
    <View style={styles.container}>
      <View style={styles.card}>
        <ImageBackground source={{ uri: card.image }} style={styles.cardImage}>
          <View style={styles.textOverlay}>
            <Text style={styles.cardTitle}>{card.title} </Text>
            <Text style={styles.cardCityName}>{card.Location}</Text>
            <Text style={styles.cardDescription}>{card.description}</Text>
          </View>
        </ImageBackground>
      </View>
    </View>
  );
};` This creates a card item that will display the image that was uploaded, the title that the listing was given, the description that was given, and the city at which the lister is located currently.
* `const auth = getAuth();const db = getDatabase();const refDB = dbRef(getDatabase());` Back end calls 
* `export default function Index() {` Main function 

 Below are constant instantiations 

* `const router = useRouter();`
* `const auth = FIREBASE_AUTH;`
* `const { longitude, latitude } = getLocation();`
* `const [index, setIndex] = React.useState(0);` Defaults index of the card stack to 0 
* `const [targetRating, setTargetRating] = useState(0);`
* `const [targetName, setTargetName] = useState('PlaceHolderName');`
* `const [targetProfilePic, setTargetProfilePic] = useState('https://firebasestorage.googleapis.com/v0/b/tradr-app-c2b3a.appspot.com/o/images%2FPlaceHolderTest_1729802771133?alt=media&token=a5539da7-ede6-49ad-a517-970583b92c9d');`
* `const onSwiped = () => { setIndex((index + 1) % data.length);  };` used to help create an infinite stack of the cards that cycles through continuously 
* `const user = auth.currentUser;`
* `const userID = user?.uid;`
* `const [allListings, setAllListings] = useState([]);`
* `const [profileModalVisible, setProfileModalVisible] = useState(false);`

Sub functions below 

* `update(dbRef(db, `users/${userID}/profileInfo`), {
    Profile_Latitude: Number(latitude),
    Profile_Longitude: Number(longitude)
    }); 
` Stores the current users latitude and longitude into their profile upon arriving at the home page after login. 
* `function getAllListings() {` 
* `const usersRef = dbRef(db, 'users');`
* `const currentUserID = auth.currentUser?.uid;`
* `const imageCards = [];` Resets the image array when getAllListings is called 
* `onValue(usersRef, (snapshot) => {
      const usersData = snapshot.val();` Is a listener function for the database to get the users profile data from the users node in the firebase and stores that value for the rest of the program to read. 
* `for (let userID in usersData) {
        if (userID === currentUserID) {
          // Skip the current user’s listings
          continue;
        }` If the userID in the loop matches that of the current users ID then it would continue over the card rather than display it. 
* `const userListings = usersData[userID].listings;` Will take all the listings under a specific user and store it 
* `const userProfile = usersData[userID].profileInfo;` Stores the specific users profile info 
* `const cityName = userProfile ? userProfile.Profile_City : "";` grabs the stored city name from the listers user Profile 
* `if (userListings) {
          for (let listingID in userListings) {
            const listing = userListings[listingID];` For users that are not the current user we fetch the listing ID's and loop through them and store those values 
* `if (listing.imageUrl) {` If the listing has a valid image then we continue 
* `imageCards.push({
              image: listing.imageUrl,
              title: listing.title,
              description: listing.description,
              listingID: listingID,
              userID: userID,
              Location: cityName 
              });` We send all the different data to the imageCard array 
* `setAllListings(imageCards);` Sends the data to the allListings variable 
* `useEffect(() => {
  if (user) { 
    getAllListings(); 
  } else { 
    console.log("User not authenticated"); 
  }
},[]);` Updates the listings 
* `const checkForMatch = (currentUserID, listerUserID, currentUserListingID, listerListingID) => {` Match checking function 
* `const currentUserSwipeRef = dbRef(db, `users/${currentUserID}/rightSwipes/${listerUserID}`);` Checks the database under the current user and retrieves the ID of the card lister and stores it 
* `const listerSwipeRef = dbRef(db, `users/${listerUserID}/rightSwipes/${currentUserID}`);` Opposite of above 
* `get(currentUserSwipeRef).then((snapshot) => {
    if (snapshot.exists()) {` gets the data stored in currentUserSwipeRef creates a snapshot and checks if a snapshot contains data if so continues to next part
* `get(listerSwipeRef).then((listerSnapshot) => {
        if (listerSnapshot.exists()) {` gets the listers data creates a snapshot and checks if the snapshot exists with data. 
* `createMatch(currentUserID, currentUserListingID, listerUserID, listerListingID);` If both conditions are met calls creatematch function 
* `const createMatch = (currentUserID, currentUserListingID, listerUserID, listerListingID) => {`
* `const matchRefCurrentUser = dbRef(db, `users/${currentUserID}/matches/${listerUserID}`);
  const matchRefLister = dbRef(db, `users/${listerUserID}/matches/${currentUserID}`);` Creates a reference in the data base labeled Matches and creates the node under the other user's userID if a match ends up being made.
* `const matchDataCurrentUser = {
    matchedAt: Date.now(),
    status: 'matched',
    currentUserID: currentUserID,            // Our ID (current user perspective)
    listerUserID: listerUserID,              // Other user's ID
  };` If a match occurs this data will go into our match node under or userID in the data base
* `const matchDataLister = {
    matchedAt: Date.now(),
    status: 'matched',
    currentUserID: listerUserID,              // Lister's ID (from their perspective)
    listerUserID: currentUserID,              // Our ID from their perspective
  };` Stored under the card listers account in the database 
* `set(matchRefCurrentUser, matchDataCurrentUser).then(() => {
      alert("Matched")` if the match occurs stores the data specified above to the reference point of the currentUser and gives a pop alert 
* `set(matchRefLister, matchDataLister)` stores the information for the lister at their reference point 
* `const handleRightSwipe = (card) => {
  const currentUserID = user?.uid;
  if (!currentUserID) {
    console.error("User is not authenticated");
    return;
  }` function that deals with reading and storing the users right swipes. 
* `const swipeData = {
    swiperID: currentUserID,
    timestamp: Date.now(),
    listingID: card.listingID, // Store listing ID in data
  };` This data will be passed to the right swipe node. Stores the current user and the ID of the card swiped on 
* `const swipeRef = dbRef(db, `users/${card.userID}/rightSwipes/${currentUserID}`);
  const currentUserListingRef = dbRef(db, `users/${currentUserID}/listings`);` Creates a reference to the rightswipes of the lister headed by current users ID and creates a listing. The second reference looks into the current Users listings and pulls all listing IDS 
* `get(currentUserListingRef)
    .then((snapshot) => {
      if (snapshot.exists()) {
        const currentUserListingID = snapshot.val();` gets the listing data creates the snapshot and checks if there is data
* ` return set(swipeRef, swipeData)` sends the swipeData to the reference point for successful right swipes
* `checkForMatch(currentUserID, card.userID, currentUserListingID, card.listingID);` function call to check for matches after previous line
* `const onSwipedRight = (index) => {
  const card = allListings[index];
  handleRightSwipe(card);
  };` Small function to keep track of the card being swiped on send it to the handle rightswipes function

* `return (
    <SafeAreaView style={styles.container} >
      <StatusBar backgroundColor={'grey'} barStyle={'dark-content'} />` handles the UI elements of the home page 
* `<Swiper` Start of the swiper component which adds functionality allowing for swiping 
* `cards={allListings}
            cardIndex={index}
            renderCard={(card) => card ? <Card card={card} /> : null}` Takes all the listings turning them into cards grabs the index and converts all the listining into card objects
* `onSwipedRight={onSwipedRight}
            onSwiper={onSwiped}
            disableBottomSwipe
            disableTopSwipe` rightswipes trigger the onSwipedRight and HandleRightSwipes 
* `animateOverlayLabelsOpacity` allows for the interested not interested popups on the cards to show depending on swipe direction 
* `infinite` refreshes the card stack at the end
* ` overlayLabels={{` contains the interested not interested labels for left and right swipes and the styling aspects 

The bottom of the home.tsx file is reserved for styling aspects of different components 


 



 




 