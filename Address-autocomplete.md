# Links

Address input autocomplete with Algolia Places, end of [Geocoding & Mapbox lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F08-Airbnb-Geocoder#source)

# Address autocomplete
1. Add the package and create the file :
```console
yarn add places.js
touch app/javascript/plugins/init_autocomplete.js
```
2. Add the autocomplete JS, looking for the HTML id `user_address` :
```js
// app/javascript/plugins/init_autocomplete.js
import places from 'places.js';

const initAutocomplete = () => {
  const addressInput = document.getElementById('user_address');
  if (addressInput) {
    places({ container: addressInput });
  }
};

export { initAutocomplete };
```
3. Include it on the webpack file :+1: 

On the javascript/packs/application.js file (the one that is loaded by webpack) : 
```js
import { initAutocomplete } from '../plugins/init_autocomplete';
initAutocomplete();
```
4. On the view where we want to have the autocompletion field, add the id : 
* simple_form : `<%= f.input :address, id: 'user_address', required: true %>`
* form_tag : `<%= text_field_tag :address,
                params[:address],
                class: "search-landing form-control w-100",
                style: "border-radius: 4px",
                id: 'search_address',
                placeholder: "Rudi-Dutschke-Straße 26, Berlin",
                required: true %>`