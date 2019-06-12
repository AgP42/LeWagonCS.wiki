# Forms
## form_for
> send a post by default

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

## simple_form
* `<%= simple_form_for [@restaurant, @review] do |f| %>` Va renvoyer un HTTP request POST `restaurant_reviews_path`