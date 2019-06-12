# Links

# Helpers
## links
> Sortcut Sublim : lt + tab
* `<%= link_to ANCHOR_TEXT, ANCHOR_URL %>`
* Links : `<%= link_to "Know more about us", about_path %>` 

## forms
* form_for : `<%= form_for(@restaurant) do |f| %>`

* simple_form : `<%= simple_form_for [@restaurant, @review] do |f| %>` Va renvoyer un HTTP request POST `restaurant_reviews_path`

## images
* `<%= image_tag "logo.png", alt: "Le Wagon", width: 200 %>` --> go display images located on the assets

