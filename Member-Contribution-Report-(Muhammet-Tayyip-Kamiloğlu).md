### Important Issues Related to the Practice Application

* [#212](https://github.com/bounswe/bounswe2023group7/issues/212): I described my API, its functionalities, its views how the schemas is created.
* [#213](https://github.com/bounswe/bounswe2023group7/issues/213): I created database schema for the random game object. We used mongoose and MongoDB because it was easy to use with node.js
* [#207](https://github.com/bounswe/bounswe2023group7/issues/207): It is related to unit tests. We used jest library because it is again easy to use with node.js.
* [#199](https://github.com/bounswe/bounswe2023group7/issues/199): Described my planned steps to create frontend views and integrating them with overall app by using React.

## Third-Party URIs
I utilized the Steam Web API. Steam API is an API which can return all apps in Steam, it can also return information about the game while taking the appid. It includes price , image, platform, developer, release date informations and so many others.
To make the API call, I used the following URI: https://api.steampowered.com/ISteamApps/GetAppList/v2/ and did not give any parameter. This URI is used to send a request to the Steam Web API. If you would like to learn more about the API, you can visit this from [here.](https://developer.valvesoftware.com/wiki/Steam_Web_API)

## API Functions
I have created two functions, including one GET request and one POST request. These functions are as follows:
* `createEvent` - POST: This function creates a new event and adds it to the database. `eventDate`, `eventTime`, and `eventLocation`. To accomplish this, a call is made to the Geocoding API using the location parameter taken from the user. From the data received in the API response, latitude address and longitude address are extracted and stored in the database along with the eventName and eventTime. The route used for this function is /api/events/createEvent
* `list` - GET: This function retrieves created events from the database. The route used for this function is /api/events/list

