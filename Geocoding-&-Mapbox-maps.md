> Geoding : pour transposer une adresse en coordonnées GPS

> Mapbox : display a map with markers, infobox, links, ...

# Links

[Geocoding & Mapbox lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F08-Airbnb-Geocoder#source)

See lecture for : 
* geocoder : 
  * gem installation
  * configuration
  * DB migration (also [here](DataBases-with-ActiveRecord#add-geocoding-to-a-model-flats-here))
  * model update to geocode automatically when an address is saved on the db)
* Mapbox : 
  * access tokens (to store on the `.env` file)
  * basics of map display with markers and info windows
  * **search on the map**
  * map design
  * heroku
* Address input autocomplete with Algolia Places

[Mapbox-gl documentation](https://docs.mapbox.com/mapbox-gl-js/api/)

[Geocoder documentation](https://github.com/alexreisner/geocoder#basic-search)

On this doc : 
* Complex search
* Reverse geocoding (give lat/long and get an address)
* configuring multiple services
* error handling

# Search using geocoder
* `Flat.near('Tour Eiffel', 10)`      # venues within 10 km of Tour Eiffel
* `Flat.near([40.71, 100.23], 20)`    # venues within 20 km of a point
* `obj.distance_to([43.9,-98.6])`  # distance from obj(that is geocoded) to point [43.9,-98.6]
* `results = Geocoder.search("Paris")`

  `results.first.coordinates
  => [48.856614, 2.3522219]  # latitude and longitude`
* `results = Geocoder.search([48.856614, 2.3522219])`

  `results.first.address => "Hôtel de Ville, 75004 Paris, France"`
* You can also look up the location of an IP addresses:
  ```
  results = Geocoder.search("172.56.21.89")
  results.first.coordinates
  => [30.267153, -97.7430608]
  results.first.country
  => "United States"
  ```


