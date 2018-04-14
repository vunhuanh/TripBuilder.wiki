## Create new session
Resets session variables
* **URL** : /api/newsession

## Get list of users
Returns json data containing a sorted list of all users in the database
* **URL** : /api/getusers
* **Method** : `GET`

## Get list of airports
Returns json data containing a sorted list of all airports in the database
* **URL** : /api/getairports
* **Method** : `GET`

## Make a new trip
Returns json data containing an array representing the trip after making a Trip object 
* **URL** : /api/trip_new
* **Method** : `POST`
* **URL parameters** : 
    * ftype: type of trip, among `One-way`, `Round-Trip`, `Multi-City`
    * src: airport of origin
    * dst: airport of destination 

## Add flight to a (multi-city) trip
Returns json data containing an array representing the trip after adding the flight to the Trip object as well as the database
* **URL** : /api/trip_add
* **Method** : `POST`
* **URL parameters** : 
    * src: airport of origin
    * dst: airport of destination 
    * tripID: obtained via session variable

## Remove flight from a (multi-city) trip
Removes flight from the Trip object as well as the database
* **URL** : /api/trip_remove
* **Method** : `POST`
* **URL parameters** : 
    * tripID
    * flightID

## Delete a trip and all the flights associated with it
Removes the trip and its flights from the database
* **URL** : /api/trip_delete
* **Method** : `POST`
* **URL parameters** : 
    * tripID

## Get all the trips associated with a particular user
Returns json data containing the user's trips
* **URL** : /api/usertrips
* **Method** : `GET`
* **Session parameters** : 
    * username

## Display all the flights associated with a trip
Returns json data containing the trip's flights
* **URL** : /api/trip_display
* **Method** : `GET`
* **Session parameters** : 
    * tripID

