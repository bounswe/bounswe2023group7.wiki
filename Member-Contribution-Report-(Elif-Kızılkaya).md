### Important Issues Related to the Practice Application

* [#131](https://github.com/bounswe/bounswe2023group7/issues/131): Learning NodeJs framework
* [#132](https://github.com/bounswe/bounswe2023group7/issues/132): Search for API
* [#133](https://github.com/bounswe/bounswe2023group7/issues/133): Learning Docker, Swagger, Testing
* [#158](https://github.com/bounswe/bounswe2023group7/issues/158): Described the functionalities I'm going to implement, their views, endpoints, model and steps to my overall task.
* [#161](https://github.com/bounswe/bounswe2023group7/issues/161): Described my database model for API with its indexes and functions.
* [#162](https://github.com/bounswe/bounswe2023group7/issues/162): Described my endpoints separately and divide my overall task into steps
* [#163](https://github.com/bounswe/bounswe2023group7/issues/163): Related to Unit test
* [#165](https://github.com/bounswe/bounswe2023group7/issues/165): Swagger API documentation
* [#173](https://github.com/bounswe/bounswe2023group7/issues/173): Constructing the frontend project (aka. client folder) & learning React
* [#185](https://github.com/bounswe/bounswe2023group7/issues/185): Frontend for Landing page - Home Page
* [#198](https://github.com/bounswe/bounswe2023group7/issues/198): Described my frontend views for my functions
* [#200](https://github.com/bounswe/bounswe2023group7/issues/200): Related to Milestone 2 report
* [#217](https://github.com/bounswe/bounswe2023group7/issues/217): Created remote database with my teammates
* [#225](https://github.com/bounswe/bounswe2023group7/issues/225): Created the README.md for server part



 
### Third-Party URIs

I utilized the IP geolocation API, which is an API provided by Abstract API. This API allows retrieving location information based on a user's IP address. It provides data such as the city, region, country, country flag, postal code, and time information which I make use of.

To make the API call, I used the following URI: [https://ipgeolocation.abstractapi.com/v1/?api_key=${process.env.LOCATION_TOKEN}&ip_address=${req.query.ip_address}](https://ipgeolocation.abstractapi.com/v1/?api_key=$%7Bprocess.env.LOCATION_TOKEN%7D&ip_address=$%7Breq.query.ip_address%7D).

This URI is used to send a request to the IP geolocation API of Abstract API. The "${process.env.LOCATION_TOKEN}" part represents the API key, which is a local environment variable and should be provided by you. The "${req.query.ip_address}" is the request parameter used to obtain the user's IP address.

If you would like to learn more about the API, you can visit this [link](https://www.abstractapi.com/api/ip-geolocation-api).

### API Functions

I have created three functions, including two GET requests and one POST request. These functions are as follows:

* `history` - **GET**:
This function retrieves the location history information of a logged-in user based on their email from the database. The route used for this function is _/api/location/history_. If the user's email is not available, indicating that they are not logged in, it returns a 400 error code. Otherwise, it successfully returns the user's location history.

Example URI: `http://18.185.125.88:8080/api/location/history`

* `addLocation` - **POST**:
This function adds the user's location information to the database using their IP address and email. To accomplish this, a call is made to the IP Geolocation API using the IP address. From the data received in the API response, the city, region, postal code, country, country flag, and current time information are extracted and stored in the database along with the user's email. If the IP address and email are not provided, it returns a 400 error code. The route used for this function is _/api/location/addLocation?ip_address=${userIP}_

Example URI: `http://18.185.125.88:8080/api/location/addLocation?ip_address=193.140.194.16`

* `findLocation` - **GET**:
In this function, the location information is returned based on the provided IP address. To achieve this, a call is made to the IP Geolocation API using the IP address. Along with the IP address, the retrieved data from the API call, including the city, region, country, country flag, postal code, and current time information, is sent as a response. The route used for this function is _/api/location/findLocation?ip_address=${userIP}_

Example URI: `http://18.185.125.88:8080/api/location/findLocation?ip_address=193.140.194.16`

These functions allow for managing location-related data, retrieving location history, adding new location entries to the database, and finding location information based on an IP address.

### Unit Tests
I created 5 tests: 2 for `/findLocation`, 2 for `/addLocation`, and 1 for `/history`. Before conducting test, I used the code my team mate Ömer Şafak Bebek provided for user authentication as below:


<img src="https://github.com/elifkizilky/Cmpe-352-Work-Environment/assets/69367633/57d461c7-f324-46b5-aba4-d066da3593ba" height = "200" width = "700" >

* `findLocation:`

<img src="https://github.com/elifkizilky/Cmpe-352-Work-Environment/assets/69367633/f4d7f127-8679-479a-8bea-d93071577a08" height = "200" width = "400" >

In the first one, I'm giving an IP address that doesn't exist, therefore it returns status code 500 internal server error. In the second one, I do not give an IP address, therefore it returns status code 400 which I defined in my `location.controller.js` file.

* `addLocation: `

<img src="https://github.com/elifkizilky/Cmpe-352-Work-Environment/assets/69367633/eb961229-c3bc-4579-9848-c7435f86eb77" height = "200" width = "350" >

In the first one, the user is not logged in but trying to add a location, this returns 401 unauthorized error due to lack of access token. In the second one IP address is not provided, thus it returns status code 400 which I defined in my `location.controller.js` file.

* `/history:`

<img src="https://github.com/elifkizilky/Cmpe-352-Work-Environment/assets/69367633/98664180-afd7-4005-a57e-21aa83311be3" height = "200" width = "300" >!

The user is logged in and therefore there is email data. Thus, it returns status code 200.

<img src="https://github.com/bounswe/bounswe2023group7/assets/69367633/4885f280-636f-4a31-ab57-4e26fdc5d5ff" height = "200" width = "400" >!

In this one, the user is not logged in; therefore it returns a 401 error code.


### Sample Calls

For successful calls to `/addLocation` and `/history`, I give an access token first. I'm using Swagger to display requests and responses (JSON, headers, status code).


* `/findLocation` successful call

![find location successful](https://github.com/bounswe/bounswe2023group7/assets/69367633/2d16f8cc-c0bb-43d1-a526-4787323625fa)


* `/findLocation` no ip_address

![findLocation fail](https://github.com/bounswe/bounswe2023group7/assets/69367633/3ccf6fc0-0a23-497f-a3e7-90a70eab9410)

* `/findLocation` with unvalid ip_address

![image](https://github.com/bounswe/bounswe2023group7/assets/69367633/0a96bed6-7e92-41bc-b676-8eb533fb1a04)

* `/addLocation` successful call

![image](https://github.com/bounswe/bounswe2023group7/assets/69367633/afe0e162-509d-48f8-a6a7-57476e8bdf48)


* `/addLocation` without authorization

![image](https://github.com/bounswe/bounswe2023group7/assets/69367633/a74fd541-f375-428d-947c-dfc0e35b0153)


* `/history` successful call

![Adsız](https://github.com/bounswe/bounswe2023group7/assets/69367633/d9961bca-bc59-4d92-b10d-b9131432f56f)


* `/history` without authorization

![image](https://github.com/bounswe/bounswe2023group7/assets/69367633/74e6ac11-2e6a-4ebc-8494-4347a84853cb)


### Other Significant Work

I made the frontend (client) folder structure and prepared the landing page which includes 10 buttons navigating to my teammates' pages. Inside the client folder, I created a pages segment and created a separate folder for each teammate. In the landing page, I connected the files in these folders with the buttons. Also, I added a header part which also includes the contributors sidebar, GitHub icon navigating to our GitHub repository. I added a background image.

### Challenges

I don't have any experience on the backend and frontend, therefore almost any of them were a new experience for me. I struggled a lot but tried to do my best.