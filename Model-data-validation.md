# Link
[ActiveRecord Validation (Rails guides)](https://guides.rubyonrails.org/active_record_validations.html)
# Validation
> Validation of the datas are made on the model

> Validation are triggered by `create`, `create!`, `save`, save!, `update`, `update!`

```ruby
# app/models/restaurant.rb
class Restaurant < ApplicationRecord
  validates :name, uniqueness: true, presence: true
  validates :address, presence: true
  validates :stars, inclusion: { in: [1, 2, 3, 4, 5] }
end
```
> If validation fails, the .save will return false. 
This has to be managed on the controller
```ruby
# app/controllers/restaurants_controller.rb
class RestaurantsController < ApplicationController
  def create
    @restaurant = Restaurant.new(restaurant_params)
    if @restaurant.save
      redirect_to restaurant_path(@restaurant)
    else
      render :new
    end
  end

  private

  def restaurant_params
    params.require(:restaurant).permit(:name, :address, :stars)
  end
end
```
> simple_form add the validation error directly on the form !

> to view the errors : `@restaurant.errors.full_messages`, it's an array