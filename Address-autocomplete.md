# Links

Address input autocomplete with Algolia Places, end of [Geocoding & Mapbox lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F08-Airbnb-Geocoder#source)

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