* [simple_form](#simple_form)
* [form_tag](#form_tag)
* [form_for](#form_for)

# Forms

## simple_form
Documentation : [http://simple-form.plataformatec.com.br/](http://simple-form.plataformatec.com.br/)
> Perfect when we have an associated model and an easy form based on that model. Need an instance of a class
```ruby
# app/views/reviews/new.html.erb
<%= simple_form_for [@restaurant, @review] do |f| %>
  <%= f.input :content %>
  <%= f.submit "add a review", class: "btn btn-primary" %>
<% end %>
```
> Va renvoyer un HTTP request POST `restaurant_reviews_path`

simple_form manage itself the validation error, but if we want to display them anyway : 
```ruby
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
It is also possible to define the header with less magic : 
```ruby
<%= simple_form_for(resource, as: resource_name, url: confirmation_path(resource_name), html: { method: :post }) do |f| %>
```

```ruby
<%= simple_form_for(resource, as: resource_name, url: password_path(resource_name), html: { method: :put }) do |f| %>
```

# Grab the datas on the controller
```ruby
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
## form_tag
Docu officielle Form_tag and form_for : [https://guides.rubyonrails.org/form_helpers.html](https://guides.rubyonrails.org/form_helpers.html)
> `form_tag` is the most basic form, it send a POST by default

example with a get request (search field) : 
```ruby
<%= form_tag movies_path, method: :get do %>
  <%= text_field_tag :query,
    params[:query],
    class: "form-control",
    placeholder: "Find a movie"
  %>
<% end %>
```

## form_for
> Less "magic" but allow more configuration. Need an instance of a class as simple_form

> send a POST by default
```ruby
Helper 	                                HTTP request
`form_for(@review)` 	                POST **`reviews_path`**
`form_for([@restaurant, @review])` 	POST **`restaurant_reviews_path`**
```

```ruby
<%= form_for(@restaurant) do |f| %>
  <%= f.label :name %>
  <%= f.text_field :name %>
  <%= f.label :address %>
  <%= f.text_field :address %>
  <%= f.submit %>
<% end %>
```
form_for with bootstrap : 
```ruby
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

