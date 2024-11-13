This file is responsible for getting location data such as coordinates and converting it to readable text in the console. Also stores the city the User is currently in to display on the cards on the home page. 

## Functions and Variables
* `const getLocation = () => {` The main function call 
* `const [errorMsg, setErrorMsg] = useState("");` Error handling used for console logging 
* `const [longitude, setLongitude] = useState("");` Variable to store longitude useState sets the default to an empty string
* `const [latitude, setLatitude] = useState("");` Repeat for Latitude 
* `const [cityName, setCity] = useState("");` Repeat for longitude 
* `const getDeviceLocation = async () => {` The working function under the main function. Will handle all the location logic. 
* `let { status } = await Location.requestForegroundPermissionsAsync();` Uses the devices permissions to allow access to location 
* `let { coords } = await Location.getCurrentPositionAsync();` Uses the devices location and returns that data under the coords variable 
* `const { latitude, longitude } = coords;` Takes the longitude and latitude variables from the coords and stores them
* `setLatitude(latitude);` changes the useState to hold the value of latitude for use 
* `setLongitude(longitude);`
* `let response = await Location.reverseGeocodeAsync({ latitude, longitude });` ReverseGeocode turns coordinates into human readable text. Stores those values based on the coordinates fed into it 
* `if (response.length > 0) {
                const cityName = response[0].city;
                setCity(cityName);
            }` If the coords are valid and response has a length greater than 0 then we take the city the user is in and store its value 
* `useEffect(() => {
        getDeviceLocation();
    }, []);
    return { latitude, longitude, cityName, errorMsg };
};` The useEffect will run the getDeviceLocation to update the values and returns the value specified 
* `export default getLocation;` Exports so other files/components can access the location data
