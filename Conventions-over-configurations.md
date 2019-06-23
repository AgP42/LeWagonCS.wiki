On this page:
* [Plural or singular ?](Conventions-over-configurations#plural-or-singular-)

***

# Plural or singular ?

| Plural | Singular |
| ------------- | ------------- |
| Name of the controller (ex: `pages`, `restaurants`) | Actions inside the controller (ex : `index`, `home`, `update`) <br> The views (has to be names as controller actions) |
| On the routing file, `resources: restaurants` | The model (ex: `Restaurant`, `Nurse`) |
| The routes to an index or to create (POST), ex: `reviews_path`) <br> If several model for a POST request route, only the last one will be pluralized (ex: `restaurant_reviews_path`) | The routes to /new or /show with /:id <br> Event with nested resources <br> ex: `new_restaurant_review_path` (GET) |