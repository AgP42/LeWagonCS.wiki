On this page:
* [before_action](Good-practices#before_action)
* [.env file for secret keys](Good-practices#env-file-for-secret-keys)
* [cut the views into partials](Good-practices#cut-the-views-into-partials)
* [Plural or singular ?](Good-practices#plural-or-singular-)

***

# before_action
```ruby
# app/controllers/restaurants_controller.rb
class RestaurantsController < ApplicationController
  before_action :set_restaurant, only: [:show, :edit, :update, :destroy]

  def show
    # ...
  end
  def edit
    # ...
  end
  def update
    # ...
  end
  def destroy
    # ...
  end

  private

  def set_restaurant
    @restaurant = Restaurant.find(params[:id])
  end
end
```
# .env file for secret keys
1. create a new branch for that : `git checkout -b envfile`
2. gemfile, add : `gem 'dotenv-rails', groups: [:development, :test]` and run `bundle install`
3. `touch .env`
4. `echo '.env*' >> .gitignore`
5. check that the .env file has been ignored : `git status`, the .env file shouldn't be on the list. If not : open manually .gitignore and check. On sublim, the .env must be display "grey" to show it is not followed by git
6. `git add .`
7. `git commit -m "Add dotenv - Protect my secret data in .env file"`

8. add your secret keys on the .env file : 
```ruby
CLOUDINARY_URL=cloudinary://298522699261255:Qa1ZfO4syfbOC-***********************8
MAPBOX_API_KEY=pk.eyJ1I********************************w
```

In production : 
* `heroku config:set CLOUDINARY_URL=cloudinary://166....`
* and check with `heroku config`

# cut the views into partials

* To display in one view some items according to another controller (ex: reviews on the page of a restaurant), the review must be on the `views/reviews/_show.html.erb` and called by : 
   ```html
    <% @restaurant.reviews.each do |review| %>
      <%= render 'reviews/show', review: review %>
    <% end %>
   ```
* Call a view from the controller : `render 'restaurants/show'`
* Cut a simple_form in a partial : 
```html
<!-- app/views/restaurants/show.html.erb -->

<!-- [...] -->

<%= render 'reviews/form', restaurant: @restaurant, review: @review %>
```
And the form on the partial : 
```html
<!-- app/views/reviews/_form.html.erb -->
<%= simple_form_for([ restaurant, review ]) do |form| %>
  <%= form.input :content, as: :text %>
  <%= form.button :submit %>
<% end %>
```

# Plural or singular ?

| Plural | Singular |
| ------------- | ------------- |
| Name of the controller (ex: `pages`, `restaurants`) | Actions inside the controller (ex : `index`, `home`, `update`) <br> The views (has to be names as controller actions) |
| On the routing file, `resources: restaurants` | The model (ex: `Restaurant`, `Nurse`) |
| The routes to an index or to create (POST), ex: `reviews_path`) <br> If several model for a POST request route, only the last one will be pluralized (ex: `restaurant_reviews_path`) | The routes to /new or /show with /:id <br> Event with nested resources <br> ex: `new_restaurant_review_path` (GET) |