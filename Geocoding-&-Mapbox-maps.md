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
---

[Mapbox-gl documentation](https://docs.mapbox.com/mapbox-gl-js/api/)

---
[Geocoder documentation](https://github.com/alexreisner/geocoder#basic-search)

On this doc : 
* Complex search
* Reverse geocoding (give lat/long and get an address)
* configuring multiple services
* error handling
---
# Geocoder
### Search using geocoder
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
# Address autocomplete
```
yarn add places.js
touch app/javascript/plugins/init_autocomplete.js
```

```
// app/javascript/plugins/init_autocomplete.js
import places from 'places.js';

const initAutocomplete = () => {
  const addressInput = document.getElementById('flat_address');
  if (addressInput) {
    places({ container: addressInput });
  }
};

export { initAutocomplete };
```
On the javascript/packs/application.js file (the one that is loaded by webpack) : 
```
import { initAutocomplete } from '../plugins/init_autocomplete';
import { initAutocompleteNurse } from '../plugins/init_autocomplete';
import { initAutocompleteHome } from '../plugins/init_autocomplete';

initAutocomplete();
initAutocompleteNurse();
initAutocompleteHome();
```
And on the view where we want to have the autocompletion field : 
* If simple_form : `<%= f.input :address, id: 'user_address', required: true %>`

# Mapbox for map display
### Adding circles on a mapbox-gl !

* On the controller :
  ```
  @markers = @nurse.districts.map do |nurse_district|
    {
      lat: nurse_district.latitude,
      lng: nurse_district.longitude,
      radius: nurse_district.radius,
      # infoWindow: render_to_string(partial: "infowindow", locals: { name: nurse_district.name })
    }
  end
  ```

* The associated javascript :
  ```
  const initMapbox = () => {
    if (mapElement) {
      const map = buildMap();
      const markers = JSON.parse(mapElement.dataset.markers);
    //  addMarkersToMap(map, markers);
      fitMapToMarkers(map, markers); // <-- this line to add
      drawCirclesAroundMarkers(map, markers);
    }
  };
  ```
* The new function to have circles :
```
const drawCirclesAroundMarkers = (map, markers) => {
  markers.forEach((marker) => {
    map.on('style.load', function() {
      map.addSource(`circle${marker.lat}`, {
        "type": "geojson",
        "data": {
          "type": "FeatureCollection",
          "features": [{
            "type": "Feature",
            "geometry": {
              "type": "Point",
              "coordinates": [ marker.lng, marker.lat]
            }
          }]
        }
      });

      map.addLayer({
        "id": `circle${marker.lat}`,
        "type": "circle",
        "source": `circle${marker.lat}`,
        "paint": {
          "circle-radius": {
            stops: [
              [0, 0],
              [20, metersToPixelsAtMaxZoom(marker.radius, marker.lat)]
            ],
            base: 2
          },
          "circle-color": "#cc33ff",
          "circle-opacity": 0.6
        }
      });
    });
  });
};
```
* And the function to be able to have a circle radius moving with the map zoom :
  ```
  const metersToPixelsAtMaxZoom = (meters, latitude) =>
    meters / 0.075 / Math.cos(latitude * Math.PI / 180)
  ```

> Full file : [init_mapbox.js](https://github.com/googleheim/mymidwife/blob/master/app/javascript/plugins/init_mapbox.js)