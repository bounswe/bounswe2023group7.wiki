### Important Issues Related to the Practice Application

* [#160](https://github.com/bounswe/bounswe2023group7/issues/160): Described the functionalities I'm going to implement, their views, endpoints, model and steps to my overall task.
* [#171](https://github.com/bounswe/bounswe2023group7/issues/171): Described my database schema for API with its indexes and functions.
* [#172](https://github.com/bounswe/bounswe2023group7/issues/172): Related to Unit test
* [#193](https://github.com/bounswe/bounswe2023group7/issues/193): Related to Frontend of my application.

 
### Third-Party URIs

I utilized the CheapShark API. This API allows retrieving games and stores information based on a user's email and game name. It provides data such as game names, game stores, prices, game images, and also best deals which I make use of.

To make the API call, I used the following URI: https://www.cheapshark.com/api/1.0/.

This URI is used to send a request to CheapShark API. 

If you would like to learn more about the API, you can visit this [link](https://apidocs.cheapshark.com/).

### API Functions

I have created four functions, including three GET requests and one POST request. These functions are as follows:

* `getGameStores` - **GET**:
This function retrieves the game stores currently available in the market. The route used for this function is _api/gaameprices/stores_.

* `getGameInfo` - **GET**:
This function retrieves the game info by it's name. To accomplish this, a call is made to CheapShark API using the game name. From the data received in the API response, there are plenty of games beginning from best match. So I get the first match from this data. If the game name is not provided, it returns a 400 error code. The route used for this function is _api/gameprices/game?name=${gamename}_

* `getGamesCart` - **GET**:
This function retrieves the games cart info by user's email. To accomplish this, a call is made to database using the user's email. From the data received, there are plenty of games which user has added to cart. The route used for this function is _api/gameprices/_. Email is retrieved from the signed user's email adress.

* `addGametoCart` - **POST**:
This function adds the searched game to the user's game cart, using user's email and current searched game. If the game or email are not provided, it returns a 400 error code. The route used for this function is _api/gameprices/add-cart_.

These functions allow for managing game stores data, retrieving game and store informations, adding new game entries to the database, and finding game information based on the game name.

### Functions

> These functions show reactions for different situations, you can examine each "if" block. Unit tests also provided for these functions.

* `getGameStores:`

<img src="https://github.com/bounswe/bounswe2023group7/assets/93437869/28853fb6-8f2c-4add-8c83-028413b2e3c5" height = "250" width = "500" >

*`getGameInfo: `

<img src="https://github.com/bounswe/bounswe2023group7/assets/93437869/e985c6ae-7530-462a-bbc7-b1f6909ccfbe" height = "500" width = "650" >

* `getGamesCart:`

<img src="https://github.com/bounswe/bounswe2023group7/assets/93437869/cef595f9-f723-4353-97af-f4ab5ce7bcfc" height = "350" width = "600" >

* `addGametoCart:`

<img src="https://github.com/bounswe/bounswe2023group7/assets/93437869/35feba70-a556-469a-ae3f-b42a5f502619" height = "700" width = "900" >



### Swagger

<img src="https://github.com/bounswe/bounswe2023group7/assets/93437869/ffcc6600-c112-4241-9fe7-0de8c0b70526" height = "300" width = "950" >

* `getGameStores:`

<img src="https://github.com/bounswe/bounswe2023group7/assets/93437869/ee7911f2-7cfb-4dce-b812-d9573eb46e8a" height = "600" width = "950" >

*`getGameInfo: `

<img src="https://github.com/bounswe/bounswe2023group7/assets/93437869/62d540de-bbf7-4494-b8ab-06ca4f5e19bc" height = "600" width = "950" >

* `getGamesCart:`

<img src="https://github.com/bounswe/bounswe2023group7/assets/93437869/9458aa49-a306-42f4-a2ed-d2c49baf46ad" height = "600" width = "950" >

* `addGametoCart:`

<img src="https://github.com/bounswe/bounswe2023group7/assets/93437869/0356d9d1-0009-4000-a18b-5e9cb30bedda" height = "600" width = "950" >

### Challenges
Since I have not many experience on web programming, everything was so new for me so this project was struggle for me considering it a whole. I learned node and react, I learned generally web programming using these framework. I tried to do my best.