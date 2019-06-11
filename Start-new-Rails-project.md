# Link
[First rails lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F01-Rails-intro#source)

# Create new project
## Init
* Go to correct folder : `cd ~/code/AgP42`
* Create the project with one of the following method : 
  * New project with local SQLite DB :`rails new nom-du-projet --skip-active-storage`
  * New project with production PostgreSQL DB : `rails new nom-du-projet --webpack --database=postgresql` Puis il faut créer la base avec `rails db:create`
  * New project with Le Wagon minimal template : `rails new \ --database postgresql \ --webpack \ -m https://raw.githubusercontent.com/lewagon/rails-templates/master/minimal.rb \ CHANGE_THIS_TO_YOUR_RAILS_APP_NAME`

## First commit
* `cd nom-du-projet`
* `git add .`
* `git commit -m "rails new"`
* `hub create` (Require the gem 'hub')
* (`git remote -v`)
* `git push origin master`