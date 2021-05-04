# API Routes


- ## Users
   - `/users`
     - **POST** create a new user
   - `/users/:id`
     - **GET** user profile
     - **PATCH** user information
     - **DELETE**a user
   - `/users/:id/favorites`
     - **GET** all favorited animals by user id
   - `/users/:id/favorites/:id`
     - **DELETE** a favorited animal by user id

- ## FavoriteAnimals
    - `/favAnims`
      - **POST** add new favorite animal in FavAnimal List
    -`/favAnims`
      - **Delete deletes a favorited animal from you FavAnimal List

- ## Favorite Animal List
  - `/FavAnimList/`
    - **GET** all FaVAnimList
  - `/users/:id`
    - **GET** a user page
  - `/users/:id/animal`
    - **GET** all favorited animals in Favorite Animal List

- ## FavoriteEducator
    - `/favEdu`
      - **POST** add new favorite educator in FavAnimal List
    -`/favAnims`
      - **Delete deletes a favorited animal from you FavAnimal List

- ## Favorite Educator List
  - `/FavEduList/`
    - **GET** all Favorite Educator List
  - `/users/:id`
    - **GET** a Favorite Educator List
  - `/users/:id/FavEduLists`
    - **GET** all favorited educator in a user page

- ##  Comment
    - `/comments`
        - **POST** create new comment
    - `/comments/:id`
        - **PATCH** edit comment
        - **DELETE** delete comment
    - `/comments/users/:id`
        - **GET** all comment by a user
    - `/comments/animals/id`
        - **GET** all comment by a animal page

- ##  locations
    - `/locations`
        - **GET** grab all locations
    - `/location/:id`
        - **GET** get a single location
    - `/animals/:id/locations`
        - **GET** all locations affiliated to that animal
    - `/animals/id/location/:id`
        - **GET** a location from a animal page



# Bonus Routes

- ## Search
    - `/search/animalName`
      - **GET** a single animal based on the name of the animal you search
    - `/search/species`
      -  **GET** a list of items associated with that species name

- ## Events
    - `/events`
     - **POST** create a new event
    - `/events/:id`
     - **PATCH** edits a created event
     - **DELETE** deletes an a created event
    - `/events/users/:id`
        - **GET** all events by a user

-  ## Organizations
   - `/organizations`
     - **POST** create a new user
   - `/organization/:id`
     - **GET** organization profile
     - **PATCH** edit organization information
     - **DELETE** a organization profile
    
## Reference API

 - ## Map / Geo Coding
   - [Geo Map](https://developers.google.com/maps/documentation/geocoding/overview?hl=en_US)
     -   Convert from latitude and longitude to addresses and back
     -   `https://maps.googleapis.com/maps/api/geocode/json?address=houseNumber+streetName+streetType, +city+name,+state&key=YOUR_API_KEY`
     -   `https://maps.googleapis.com/maps/api/geocode/json?components=locality:santa+cruz|country:ES &key=YOUR_API_KEY`
     -   reverse geocoding  `https://maps.googleapis.com/maps/api/geocode/json?latlng=40.714224,-73.961452&key=YOUR_API_KEY`
     -   Components Routes that can be used:  `postal_code`  `country`  `route`  `locality`  `administrative_area`
     -   Returns JSON, inside the JSON there is results which is an array of objects, address_component, formatted_address(can abstract parts of address), geometry(has the latitude and longitude), location_type, viewport(contains the bounds of the address ), place_id, plus_code.

