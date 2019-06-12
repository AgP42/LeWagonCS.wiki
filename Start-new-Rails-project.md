# Link
[First rails lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F01-Rails-intro#source)

# Create new project
## Think !
* Model : quelles sont les infos à manipuler
* Controller : contient toutes nos “user actions”
* View : user interactions
* Routeur
## Init
* Go to correct folder : `cd ~/code/AgP42`
* Create the project with one of the following method : 
  * New project with local SQLite DB :`rails new nom-du-projet --skip-active-storage`
  * New project with production PostgreSQL DB : `rails new nom-du-projet --webpack --database=postgresql` Puis il faut créer la base avec `rails db:create`
  * New project with Le Wagon minimal template : `rails new \ --database postgresql \ --webpack \ -m https://raw.githubusercontent.com/lewagon/rails-templates/master/minimal.rb \ CHANGE_THIS_TO_YOUR_RAILS_APP_NAME`
#### Le Wagon Minimal template

This is included already if you created the project with the minimal template, otherwise :
* `yarn add bootstrap` `yarn add jquery popper.js`
* ajouter dans le gemfile : `gem 'simple_form'` puis `bundle install` 
* `rails generate simple_form:install --bootstrap`
* `mv app/assets/stylesheets/application.css app/assets/stylesheets/application.scss`
* in /* app/assets/stylesheets/application.scss */ : `@import "bootstrap/scss/bootstrap";`

## First commit
* `cd nom-du-projet`
* `git add .`
* `git commit -m "rails new"`
* `hub create` (Require the gem 'hub')
* (`git remote -v`)
* `git push origin master`

## Create a controller
> A controller is always PLURIAL
* `rails generate controller pages contact about` --> this create a controller named 'PagesController' with 2 methods : 'contact' and 'about', with the associated views and routes.  
* `rails g controller requests index show new create edit update destroy` --> a controller with full CRUD

## Create a model
> A model is always SINGULAR
> The model is associated to a table in the DB, the migration will be created by rails with the model
* `rails generate model Restaurant name:string stars:integer`
* `rails g model Review name content:text restaurant:references` 
> if no type given : "String"

It will generate the following migration : 
```
# db/migrate/YYYYMMDDHHMMSS_create_restaurants.rb
class CreateRestaurants < ActiveRecord::Migration[5.1]
  def change
    create_table :restaurants do |t|
      t.string :name
      t.integer :stars

      t.timestamps
    end
  end
end
```
* Then : `rails db:migrate`

## In case of error
* `rails destroy [...]` with reverse any `rails generate [...]
