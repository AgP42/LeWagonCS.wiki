# Create a DB with empty schema
* `rails db:create` --> not always necessary
# Create a new table
> A table is usually associated to a model, so we should create a model to have the migration generated

> A model is always SINGULAR, buut the table generated will be PLURIAL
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

