# Link

[AJAX lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F10-Airbnb-Ajax-in-Rails#source)

# How to
## Add a review (POST request by `simple_form`)
1. **configure** the form for ajax : 
```ruby
# config/application.rb

# [...]
  class Application < Rails::Application
    config.action_view.embed_authenticity_token_in_remote_forms = true
    # [...]
  end
```
2. on the **view**, defines the forms as `remote`. The "submit" button will trigger the AJAX : 
```html
<!-- app/views/reviews/_form.html.erb -->
<%= simple_form_for([ restaurant, review ], remote: true) do |form| %>
  <%= form.input :content %>
  <%= form.button :submit %>
<% end %>
```
3. manage both ajax and no js redirection on the **controller**, so it will work even with js disabled
```ruby
# app/controllers/reviews_controller.rb
class ReviewsController < ApplicationController
  def create
    # [...]
    if @review.save
      respond_to do |format|
        format.html { redirect_to restaurant_path(@restaurant) }
        format.js  # <-- will render `app/views/reviews/create.js.erb`
      end
    else
      respond_to do |format|
        format.html { render 'restaurants/show' }
        format.js  # <-- idem
      end
    end
  end

  # [...]
end
```
4. on the **view**, define the javascript to be executed to update the DOM
```js
// app/views/reviews/create.js.erb
// Here you generate *JavaScript* that would be executed in the browser
function refreshForm(innerHTML) {
  const newReviewForm = document.getElementById('new_review');
  newReviewForm.innerHTML = innerHTML;
}

function addReview(reviewHTML) {
  const reviews = document.getElementById('reviews');
  reviews.insertAdjacentHTML('beforeend', reviewHTML);
}

<% if @review.errors.any? %>
  refreshForm('<%= j render "reviews/form", restaurant: @restaurant, review: @review %>');
<% else %>
  addReview('<%= j render "reviews/show", review: @review %>');
  refreshForm('<%= j render "reviews/form", restaurant: @restaurant, review: Review.new %>');
<% end %>
```
## delete a review (DELETE request by `link_to`)
1. (no configuration)
2. on the **view**, defines the link as `remote`, the button will trigger the AJAX : 
```html
<!-- app/views/restaurants/index.html.erb -->
<ul>
  <% @restaurants.each do |restaurant| %>
    <li data-restaurant-id="<%= restaurant.id %>">
      <%= restaurant.name %>
      <%= link_to "Delete", restaurant, method: :delete, remote: true %>
    </li>
  <% end %>
</ul>
```
3. on the **controller**, destroy the element "as usual" :
```ruby
# app/controllers/restaurants_controller.rb
class RestaurantsController < ApplicationController
  # TODO: Add the `destroy` action to the
  #       `restaurants` resources in `config/routes.rb`
  def destroy
    @restaurant = Restaurant.find(params[:id])
    @restaurant.destroy
  end
end
```
4. on the **view**, define the javascript to be executed to update the DOM
```js
// app/views/restaurants/destroy.js.erb
document.querySelector("[data-restaurant-id='<%= @restaurant.id %>']")
  .remove();
```