# before_action
```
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
1. gemfile, add : `gem 'dotenv-rails', groups: [:development, :test]` and run `bundle install`
2. `touch .env`
3. `echo '.env*' >> .gitignore`
4. check that the .env file has been ignored : `git status`, the .env file shouldn't be on the list
5. git add .
6. git commit -m "Add dotenv - Protect my secret data in .env file"

7. add your secret keys on the .env file : `CLOUDINARY_URL=cloudinary://298522699261255:Qa1ZfO4syfbOC-***********************8`

In production : 
* `heroku config:set CLOUDINARY_URL=cloudinary://166....`
* and check with `heroku config`

