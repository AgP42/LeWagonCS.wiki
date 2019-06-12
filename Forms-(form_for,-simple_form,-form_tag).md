# Forms

## simple_form
> Perfect when we have an associated model and an easy form based on that model. Need an instance of a class
```
# app/views/reviews/new.html.erb
<%= simple_form_for [@restaurant, @review] do |f| %>
  <%= f.input :content %>
  <%= f.submit "add a review", class: "btn btn-primary" %>
<% end %>
```
> Va renvoyer un HTTP request POST `restaurant_reviews_path`

simple_form manage itself the validation error, but if we want to display them anyway : 
```
<!-- app/views/restaurants/_form.html.erb -->
<%= simple_form_for(@restaurant) do |f| %>
  <% if @restaurant.errors.any? %>
    <div class="errors-container">
      <ul>
        <% @restaurant.errors.full_messages.each do |message| %>
          <li><%= message %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

  <!-- [...] all the fields -->
<% end %>
```

# Grab the datas on the controller
```
# app/controllers/restaurants_controller.rb
class RestaurantsController < ApplicationController
  def create
    @restaurant = Restaurant.new(restaurant_params)
    @restaurant.save
  end

  def update
    @restaurant = Restaurant.find(params[:id])
    @restaurant.update(restaurant_params)
  end

  private

  def restaurant_params
    # *Strong params*: You need to *whitelist* what can be updated by the user
    # Never trust user data!
    params.require(:restaurant).permit(:name, :address)
  end
end
```
## form_for
> Less "magic" but allow more configuration. Need an instance of a class as simple_form

> send a POST by default
```
Helper 	                                HTTP request
`form_for(@review)` 	                POST **`reviews_path`**
`form_for([@restaurant, @review])` 	POST **`restaurant_reviews_path`**
```

```
<%= form_for(@restaurant) do |f| %>
  <%= f.label :name %>
  <%= f.text_field :name %>
  <%= f.label :address %>
  <%= f.text_field :address %>
  <%= f.submit %>
<% end %>
```
form_for with bootstrap : 
```
<%= form_for(@restaurant) do |f| %>
  <div class="form-group">
    <%= f.label :name %>
    <%= f.text_field :name, class: 'form-control' %>
  </div>

  <div class="form-group">
    <%= f.label :address %>
    <%= f.text_field :address, class: 'form-control' %>
  </div>

  <%= f.submit class: 'btn btn-primary' %>
<% end %>
```
> Bonne pratique : definir la form dans un partial qui sera appelée pour new et edit via `<%= render 'form', restaurant: @restaurant %>`