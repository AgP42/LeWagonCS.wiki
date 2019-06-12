# Content on this page
* [Link](DataBases-with-ActiveRecord#link)
* [Create a DB with empty schema](DataBases-with-ActiveRecord#create-a-db-with-empty-schema)
* [Create a new table](DataBases-with-ActiveRecord#create-a-new-table)
* [Table modification](DataBases-with-ActiveRecord#table-modifications)
* [DB commands](DataBases-with-ActiveRecord#db-commands-)

# Link
[Article Medium](https://medium.com/forest-admin/rails-migrations-tricks-guide-code-cheatsheet-included-dca935354f22)

[Le Wagon DB Tool](https://kitt.lewagon.com/db/)

[Le Wagon ActiveRecord Basics](https://kitt.lewagon.com/knowledge/lectures/03-AR-Database%2F03-ActiveRecord-Basics#source)

[Le Wagon ActiveRecord Associations & Validations](https://kitt.lewagon.com/knowledge/lectures/03-AR-Database%2F04-ActiveRecord-Advanced#source)
# Create a DB with empty schema
* `rails db:create` --> not always necessary
# Create a new table
## new table associated to a model
> A table is usually associated to a model, so we should create a model to have the migration generated

> A model is always SINGULAR, but the table generated will be PLURIAL
* `rails generate model Restaurant name:string stars:integer`
* `rails g model Review name content:text restaurant:references`

Then : check the migration file generated, it should looks like : 

```
class CreateNurses < ActiveRecord::Migration[5.2]
  def change
    create_table :nurses do |t|
      t.string :first_name
      t.string :last_name
      t.string :email
      t.string :address
      t.string :profile_pic
      t.text :description

      t.timestamps
    end
  end
end
```
or with references : 
```
class CreateRequests < ActiveRecord::Migration[5.2]
  def change
    create_table :requests do |t|
      t.references :user, foreign_key: true
      t.references :nurse, foreign_key: true
      t.string :status

      t.timestamps
    end
  end
end
```
When it is ok, run the migration with : `rails db:migrate`
## new table without model
* `rails generate migration CreateUser`

and then update the migration file as before
## Create a join table
* `rails generate migration CreateJoinTableCabpoolLocality cabpool locality`
# Table modifications
## Add fields to an existing table
* `rails generate migration AddEmailToUsers email:string` --> va générer direct avec la ligne pour la nouvelle column
sinon : 
* `rails g migration AddStuffToUsers` : Va créer une nouvelle migration pour la table users

then manually edit the file : 
```
class AddStuffToUsers < ActiveRecord::Migration[5.2]
  def change
    add_column :users, :first_name, :string
    add_column :users, :last_name, :string
    add_column :users, :address, :string
    add_column :users, :profile_pic, :string
    add_column :users, :due_date, :date
  end
end
```
## Delete a column 
* `rails generate migration RemoveFieldNameFromTableName field_name:datatype`
## Change a column name
* `rails g migration ChangeColumnName`
```
class ChangeColumnName < ActiveRecord::Migration
  def change
    rename_column :table_name, :old_column, :new_column
  end
end
```
## methods to be used in `change`

* add_column
* change_column
* rename_column
* remove_column

# DB commands : 
* `rails db:create` Create the db with empty schema
* `rails db:migrate` To write the first schema or any schema modif
* `rails db:seed` Run the db/seed.rb file
* `rails db:rollback` Reverse last migration. Can be launched several time to reverse several migrations. Then remove migration file manually
* `rails db:drop` Delete the DB
* `rails db:reset` Drop + redo the actual schema + seed
