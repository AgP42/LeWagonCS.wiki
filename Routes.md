On this page : 
* [Links](Routes#links)
* [When we are lost](Routes#when-we-are-lost)
* [Basic routes](https://github.com/AgP42/LeWagonCS/wiki/Routes#basics-routes)
* [Advanced routes](Routes#advanced-routes)
  * [collection](Routes#collection)
  * [member](Routes#member)
  * [nested resources](Routes#nested-resources)
  * [namespaced routing](Routes#namespaced-routing)
* [Keep data on the url](Routes#keep-data-on-the-url)
---

# Links
[Advanced routing Lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F03-Rails-restaurant-reviews#source)

[Rails guide Routing](https://guides.rubyonrails.org/routing.html)

# When we are lost
> `rails routes` --> display all the routes
# Basics routes
* Les 7 routes du CRUD en 1 ligne : `resources :restaurants`
* Correspond to :
  * get "restaurants", to: "restaurants#index"
  * get "restaurants/new", to: "restaurants#new"
  * post "restaurants", to: "restaurants#create"
  > NB: The `show` route needs to be *after* `new` route.
  * get "restaurants/:id", to: "restaurants#show"
  * get "restaurants/:id/edit", to: "restaurants#edit"
  * patch "restaurants/:id", to: "restaurants#update"
  * delete "restaurants/:id", to: "restaurants#destroy"

will generate : 

![routes](https://raw.githubusercontent.com/AgP42/LeWagonCS/master/img/Capture%20d%E2%80%99%C3%A9cran%20du%202019-06-12%2010-08-27.png)

* Limiter à certaines : `resources :restaurants, only: [:create, :index, :destroy]`

* root : 
```ruby
root to: 'pages#home'
```

# Advanced routes
## Collection
> On the same controller, for a selection list of the same element

> Access in : `GET /restaurants/top`
```ruby
Rails.application.routes.draw do
  resources :restaurants do
    collection do                       # collection => no restaurant id in URL
      get 'top'                         # RestaurantsController#top
    end
  end
end
```
And in the controller itself : 
```ruby
def top
  @restaurants = Restaurant.where(stars: 5)
end
```

## member
> On the same controller, details about an element, for example the chef on each restaurant

> Access in : `GET /restaurants/42/chef`
```ruby
Rails.application.routes.draw do
  resources :restaurants do
    member do                             # member => restaurant id in URL
      get 'chef'                          # RestaurantsController#chef
    end
  end
end
```
And in the controller itself : 
```ruby
def chef
  @restaurant = Restaurant.find(params[:id])
  @chef_name = @restaurant.chef
end
```

## Nested resources
> On a separate controller, for element attached to one of the main element. The new model has a reference to the main one (Review belongs_to restaurant)

> It allow to have in the params both the id of the element and the id of the "parent" element. `params[:id]` and `params[restaurant_id]`

> Access in `GET /restaurants/42/reviews/new`
> or `POST /restaurants/42/reviews`

```ruby
Rails.application.routes.draw do
  resources :restaurants do
    resources :reviews, only: [ :new, :create ]
  end
end
```
## Namespaced routing
> To have 2 controllers with the same name but for different users (admin or nurse/parent)

```ruby
Rails.application.routes.draw do
  namespace :admin do
    resources :restaurants, only: [:index]
  end
end
```
# Keep data on the url
1. On the inital controller, save the params on instances variables
  ```ruby
  @search_date = params[:date]
  @search_address = params[:address]
  ```
2. On the view, on the link to return (or continue), add the instances variables datas
  ```erb
    <%= link_to "Back to search", nurses_path(date: @search_date, address: @search_address), class: "btn-third" %>
  ```
3. On the controller to the next page, the datas are available on `params`, as any GET or POST request