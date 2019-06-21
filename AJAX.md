Content on this page :
* [Link](AJAX#link)
* [How to](AJAX#how-to)
  * [Add a review (POST request through `simple_form`](AJAX#add-a-review-post-request-by-simple_form)
  * [Delete a review (DELETE request through `link_to`](AJAX#delete-a-review-delete-request-by-link_to)
  * [Toggle a button (POST request through `button_to`](AJAX#toggle-a-button-selectunselect-post-request-by-button_to)

***

# Link

[AJAX lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F10-Airbnb-Ajax-in-Rails#source)

# How to
> Always the same flow : 
> 1. configure (if needed)
> 2. define the request on the view as "remote" (simple_form, button_to, link_to, ...)
> 3. update the controller to redirect to js or html
> 4. define the javascript (on the view) to be executed to update the DOM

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
## Delete a review (DELETE request by `link_to`)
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
## Toggle a button select/unselect (POST request by `button_to`)
1. (no configuration)
2. on the **views**, defines both buttons as `remote`, each button will trigger the AJAX : 
Choice of the button to display :
   ```erb
   <div id="<%= nurse.id %>">
        <% if session[:selection].nil? || session[:selection].exclude?(nurse.id.to_s) %>
          <%= render 'btn_select', nurse: nurse  %>
        <% else  %>
          <%= render 'btn_unselect', nurse: nurse  %>
        <% end %>
      </div>
   ```
Both partial buttons :
```erb
<!-- app/views/nurses/_btn_select.html.erb -->

<%= button_to "Select me!", selections_path, params: { id: nurse.id },
:class => "btn btn-primary", nurse_select_btn: nurse.id, remote: true %>
```
```erb
<!-- app/views/nurses/_btn_unselect.html.erb -->

<%= button_to "Unselect me!", selection_path(nurse), method: :delete,
        :class => "btn btn-transparent",
        :style => "border: 2px solid blue",
        nurse_unselect_btn: nurse.id, remote: true %>
```
3. on the **controller**, update the create and destroy method to render or the js or the html :
```ruby
# app/controllers/selections_controller.rb
def create
    session[:selection] ||= Array.new
    session[:selection] << params[:id]
    @nurse = Nurse.find(params[:id])

    respond_to do |format|
      format.html { redirect_back(fallback_location: root_path) }
      format.js  # <-- will render `app/views/reviews/create.js.erb`
    end

  end

  def destroy
    session[:selection].delete(params[:id])
    @nurse = Nurse.find(params[:id])

    respond_to do |format|
      format.html { redirect_back(fallback_location: root_path) }
      format.js  # <-- will render `app/views/reviews/destroyb`
    end
  end

```
4. on the **view**, define the javascript to be executed to update the DOM
```js
// app/views/selections/create.js.erb AND
// app/views/selections/show.js.erb (duplicate the code... beurk...)

function replaceBtn() {
  console.log('<%= session[:selection] %>');
  <% if session[:selection].nil? || session[:selection].exclude?(@nurse.id.to_s) %>
    const btn = "<%= j render 'nurses/btn_select', nurse: @nurse  %>"
  <% else  %>
    const btn = "<%= j render 'nurses/btn_unselect', nurse: @nurse  %>"
  <% end %>

  const element = document.getElementById("<%= @nurse.id %>")
  element.innerHTML = btn
}

replaceBtn();
```
