### Important Issues Related to the Practice Application

* [#195](https://github.com/bounswe/bounswe2023group7/issues/195): Described the functionalities I'm going to implement, their views, endpoints, model and steps to my overall task.
* [#196](https://github.com/bounswe/bounswe2023group7/issues/196): Described my database model. I defined what it will look like, by giving approximate indexes.
* [#208](https://github.com/bounswe/bounswe2023group7/issues/208): Related to Unit test.
* [#197](https://github.com/bounswe/bounswe2023group7/issues/197): Described my planned steps to create frontend views and integrating them with overall app.

## Third-Party URIs
I utilized the Geocoding API. The Geocoding API is a service that accepts a list of places as addresses, latitude/longitude coordinates, or Place IDs. It converts each address into latitude/longitude coordinates or a Place ID, or converts each set of latitude/longitude coordinates or a Place ID into an address. 
To make the API call, I used the following URI: https://maps.googleapis.com/maps/api/geocode/json while giving Location and GEOCODING_TOKEN as parameter. This URI is used to send a request to the Geocoding API. If you would like to learn more about the API, you can visit this from [here.](https://developers.google.com/maps/documentation/geocoding/overview?hl=en)

## API Functions
I have created two functions, including one GET request and one POST request. These functions are as follows:
* `createEvent` - POST: This function creates a new event and adds it to the database. `eventDate`, `eventTime`, and `eventLocation`. To accomplish this, a call is made to the Geocoding API using the location parameter taken from the user. From the data received in the API response, latitude address and longitude address are extracted and stored in the database along with the eventName and eventTime. The route used for this function is /api/events/createEvent
* `list` - GET: This function retrieves created events from the database. The route used for this function is /api/events/list

## Unit Tests
![Ekran Alıntısı](https://github.com/bounswe/bounswe2023group7/assets/61520034/9031d61f-749a-4030-9863-9e392ba5c966)
![Ekran Alıntısı2](https://github.com/bounswe/bounswe2023group7/assets/61520034/a5bd9427-69cd-4b5f-a041-b3d9aeed3a82)

* I wrote two test cases for `/createEvent`. In first one, I check whether time parameter is given in a wrong format. If it is I returned status code of 400. In the second one I check whether eventName parameter is empty. If it is I returned status code of 400.

## Sample Calls
I'm using Postman to display requests and responses.

* `/events/list` successful call:
![list get success](https://github.com/bounswe/bounswe2023group7/assets/61520034/f52d0e41-e9da-4345-9bce-509e1a93a2d4)

* `/events/list` invalid POST request:
![list invalid post request](https://github.com/bounswe/bounswe2023group7/assets/61520034/35958252-007c-461b-a7f8-8874cbe0695e)

* `/events/createEvent` successful POST request:
![createEvent Post success](https://github.com/bounswe/bounswe2023group7/assets/61520034/0a03b3f3-0f9f-4b6b-aba6-f334f93e10d9)

* `/events/createEvent` invalid GET request:
![createEvent invalid get request](https://github.com/bounswe/bounswe2023group7/assets/61520034/ab212610-e742-4134-b9d8-cc0cebf6658a)

* `/events/createEvent` eventName is not provided:
![createEvent eventName not provided](https://github.com/bounswe/bounswe2023group7/assets/61520034/7c29f6a0-4942-4031-83d5-08bce4fb0fdd)

* `/events/createEvent` provided time format is invalid:
![createEvent invalid time format](https://github.com/bounswe/bounswe2023group7/assets/61520034/ccd9ad74-581f-4b86-83bc-cb4bc8f9e806)


## Challanges
Since I have not any experience on web programming, I started everything else from stracth. Thus in the first phase of the work, I struggled a lot. I learned Node.js, React.js, and web programming principles.
