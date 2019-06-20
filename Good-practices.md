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

