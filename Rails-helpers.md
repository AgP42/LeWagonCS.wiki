# Links

# Helpers
## links
* Links : `<%= link_to "Know more about us", about_path %>` Sortcut Sublim : lt + tab

## forms
* form_for : `<%= form_for(@restaurant) do |f| %>`

* simple_form : `<%= simple_form_for [@restaurant, @review] do |f| %>` Va renvoyer un HTTP request POST `restaurant_reviews_path`