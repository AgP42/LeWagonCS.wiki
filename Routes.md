# Links
[Advanced routing Lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F03-Rails-restaurant-reviews#source)

[Rails guide Routing](https://guides.rubyonrails.org/routing.html)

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

# Advances routes
## Collection
> On the same controller, for a selection list of the same element

> Access in : `GET /restaurants/top`
```
Rails.application.routes.draw do
  resources :restaurants do
    collection do                       # collection => no restaurant id in URL
      get 'top'                         # RestaurantsController#top
    end
  end
end
```
And in the controller itself : 
```
  def top
    @restaurants = Restaurant.where(stars: 5)
  end
```

## member
> On the same controller, details about an element, for example the chef on each restaurant

> Access in : `GET /restaurants/42/chef`
```
Rails.application.routes.draw do
  resources :restaurants do
    member do                             # member => restaurant id in URL
      get 'chef'                          # RestaurantsController#chef
    end
  end
end
```
And in the controller itself : 
```
  def chef
    @restaurant = Restaurant.find(params[:id])
    @chef_name = @restaurant.chef
  end
```