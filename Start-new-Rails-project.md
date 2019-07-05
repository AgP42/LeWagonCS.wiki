On this page : 
* [Links](Start-new-Rails-project#links)
* [Create new projects](Start-new-Rails-project#create-new-project)
  * [Think](Start-new-Rails-project#think-)
  * [Init](Start-new-Rails-project#init)
    * [Le Wagon Minimal Template](Start-new-Rails-project#le-wagon-minimal-template)
  * [First Commit](Start-new-Rails-project#first-commit)
  * [Create a controller](Start-new-Rails-project#create-a-controller)
  * [Create a model](Start-new-Rails-project#create-a-model)
  * [In case of error](Start-new-Rails-project#in-case-of-error)

***

# Links
[**Le Wagon CheatSheets - Starting a project**](https://kitt.lewagon.com/knowledge/cheatsheets/starting_a_project)

[First rails lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F01-Rails-intro#source)

# Create new project
## Think !
* That are the User stories ?
* DataBase schema ([DB tool](https://kitt.lewagon.com/db))
* Mockups
* Routes
* Model : quelles sont les infos à manipuler
* Controller : contient toutes nos “user actions”
* View : user interactions
## Init
* Go to correct folder : `cd ~/code/AgP42`
* Create the project with one of the following method : 
  * New project with local SQLite DB :`rails new nom-du-projet --skip-active-storage`
  * New project with production PostgreSQL DB : `rails new nom-du-projet --webpack --database=postgresql` Puis il faut créer la base avec `rails db:create`
  * New project with Le Wagon minimal template : `rails new --database=postgresql --webpack -m https://raw.githubusercontent.com/lewagon/rails-templates/master/minimal.rb CHANGE_THIS_TO_YOUR_RAILS_APP_NAME`
  * Le wagon template minimal + devise : `rails new \
  --database postgresql \
  --webpack \
  -m https://raw.githubusercontent.com/lewagon/rails-templates/master/devise.rb \
  CHANGE_THIS_TO_YOUR_RAILS_APP_NAME`

Other Le Wagon templates : [lewagon/rails-templates](https://github.com/lewagon/rails-templates)

And to update the template from Bootstrap 3 to 4 : [Tutorial Le Wagon upgrade to bootstrap 4](https://kitt.lewagon.com/knowledge/tutorials/upgrade_rails_templates_to_bootstrap_4)

#### Le Wagon Minimal template
* Bootstrap, (JS Dependency: jQuery & Popper.js)
* Font Awesome
* Simple Form
* Autoprefixer
* Le Wagon's Stylesheets

This is included already if you created the project with the minimal template, otherwise :
* Bootstrap : `yarn add bootstrap` `yarn add jquery popper.js`
* Simple_form, font-awesome and autoprefixer : 
  * ajouter dans le gemfile : 
   ```ruby
   # Gemfile
   gem 'autoprefixer-rails'
   gem 'font-awesome-sass', '~> 5.6.1'
   gem 'simple_form'
   ```
  * puis `bundle install` and `rails generate simple_form:install --bootstrap`
* SCSS : `mv app/assets/stylesheets/application.css app/assets/stylesheets/application.scss`
* Bootstrap in scss : in /* app/assets/stylesheets/application.scss */ : `@import "bootstrap/scss/bootstrap";`
* Le wagon stylesheet : 
   ```bash
   rm -rf app/assets/stylesheets
   curl -L https://github.com/lewagon/rails-stylesheets/archive/master.zip > stylesheets.zip
   unzip stylesheets.zip -d app/assets && rm -f stylesheets.zip && rm -f app/assets/rails-stylesheets-master/README.md
   mv app/assets/rails-stylesheets-master app/assets/stylesheets
   ```

## First commit
* `cd nom-du-projet`
* `git add .`
* `git commit -m "rails new"`
* `hub create` (Require the gem 'hub')
* (`git remote -v`)
* `git push origin master`

Retrieve a project (other teammates), once the project has been pushed on github

All the other teammates, must retrieve the project.
```zsh
git clone git@github.com:username/PROJECT-NAME.git
cd PROJECT-NAME

bundle install
yarn install
rails db:create db:migrate
touch .env
echo '.env*' >> .gitignore # if not already in .gitignore
```

## Create a controller
> A controller is always PLURIAL
* `rails generate controller pages contact about` --> this create a controller named 'PagesController' with 2 methods : 'contact' and 'about', with the associated views and routes.  
* `rails g controller requests index show new create edit update destroy` --> a controller with full CRUD
* use `--skip-routes` option on your new controller to avoid the creation of the route on the router file

## Create a model
> A model is always SINGULAR
> The model is associated to a table in the DB, the migration will be created by rails with the model
* `rails generate model Restaurant name:string stars:integer`
* `rails g model Review name content:text restaurant:references` 
> if no type given : "String"

It will generate the following migration : 
```ruby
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
