# Content on this page
* [Links](DataBases-with-ActiveRecord#links)
* [Create a DB with empty schema](DataBases-with-ActiveRecord#create-a-db-with-empty-schema)
* [Create a new table](DataBases-with-ActiveRecord#create-a-new-table)
  * [associated to a model](DataBases-with-ActiveRecord#new-table-associated-to-a-model)
  * [without model](DataBases-with-ActiveRecord#new-table-without-model)
  * [join table](DataBases-with-ActiveRecord#create-a-join-table)
* [Table modification](DataBases-with-ActiveRecord#table-modifications)
  * [add column](DataBases-with-ActiveRecord#add-column)
     * [Add geocoding to an existing model](#add-geocoding-to-a-model-flats-here)
  * [delete column](DataBases-with-ActiveRecord#delete-a-column)
  * [change column name](DataBases-with-ActiveRecord#change-a-column-name)
  * [rename table](DataBases-with-ActiveRecord#rename_table)
  * [add references (normal and polymorphics)](DataBases-with-ActiveRecord#add-references-existing-column)
* [drop table](DataBases-with-ActiveRecord#drop-table)
* [DB commands](DataBases-with-ActiveRecord#db-commands-)

***

# Links
[**Le wagon CheatSheets ActiveRecord**](https://kitt.lewagon.com/knowledge/cheatsheets/activerecord)

[**Le wagon CheatSheets ActiveRecord Advanced**](https://kitt.lewagon.com/knowledge/cheatsheets/activerecord_advanced)

[**Le Wagon DB Tool**](https://kitt.lewagon.com/db/)

[Article Medium](https://medium.com/forest-admin/rails-migrations-tricks-guide-code-cheatsheet-included-dca935354f22)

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

```ruby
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
```ruby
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
> Attention, create only the table without any model, probably not what you want !
* `rails generate migration CreateJoinTableCabpoolLocality cabpool locality`
# Table modifications
## Add column
* `rails generate migration AddEmailToUsers email:string` --> va générer direct avec la ligne pour la nouvelle column
sinon : 
* `rails g migration AddStuffToUsers` : Va créer une nouvelle migration pour la table users

then manually edit the file : 
```ruby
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
### Add geocoding to a model (Flats here)
* `rails g migration AddCoordinatesTo*Flats* latitude:float longitude:float`
* `rails db:migrate`
## Delete a column 
* `rails generate migration RemoveFieldNameFromTableName field_name:datatype`
ou
* `remove_column :nurse_languages, :nurse_id`

## Change a column name
* `rails g migration ChangeColumnName`
```ruby
class ChangeColumnName < ActiveRecord::Migration
  def change
    rename_column :table_name, :old_column, :new_column
  end
end
```
## rename_table
```ruby
class ChangeNursesToNursesOld < ActiveRecord::Migration[5.2]
  def change
    rename_table :nurses, :nurses_old
  end
end
```
## add references (existing column)
### normal references
```ruby
class AddNurseToLanguageNurses < ActiveRecord::Migration[5.2]
  def change
    add_reference :nurse_languages, :nurse, foreign_key: true
  end
end
```
### polymorphic reference
> Polymorphic references allow to reference one OR another table_id. To do so, 2 fields are added : type and id

> example here : On the table "messages", the "author" can be a "user" or a "nurse"
```ruby
class AddAuthorToMessages < ActiveRecord::Migration[5.2]
  def change
    add_reference :messages, :author, polymorphic: true, index: true
  end
end
```
Result on the schema (table "messages") : 
```ruby
    t.index ["author_type", "author_id"], name: "index_messages_on_author_type_and_author_id"
    t.index ["request_id"], name: "index_messages_on_request_id"
```
And on the models : 
* message : 
   ```ruby
   belongs_to :request
   belongs_to :author, polymorphic: true`
   ```
* user AND nurse : 
   ```ruby
   has_many :requests
   has_many :messages, through: :requests
   has_many :messages, :as => :author
   ```

# Drop table
```ruby
class DropOldNurses < ActiveRecord::Migration[5.2]
  def change
    drop_table :old_nurses
  end
end
```
# DB commands : 
* `rails db:create` Create the db with empty schema
* `rails db:migrate` To write the first schema or any schema modif
* `rails db:seed` Run the db/seed.rb file
* `rails db:rollback` Reverse last migration. Can be launched several time to reverse several migrations. Then remove migration file manually
* `rails db:drop` Delete the DB
* `rails db:reset` Drop + redo the actual schema + seed
