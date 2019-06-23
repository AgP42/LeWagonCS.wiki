> L'authorization permet de définir qui peut faire quoi pour des utilisateurs loggés (avec Devise par exemple)

# Link
[Authorization & Pundit Lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F07-Airbnb-Facebook-connect#source)

Voir le cours pour le setup initial

[**Le Wagon Cheatsheets - pundit**](https://kitt.lewagon.com/knowledge/cheatsheets/pundit)

# Usage
> `authorize @restaurant` : pour appeler le policy lié à la classe dont est issue l'instance `@restaurant`. Le nom de cette instance n'a pas d'importance ! `blablaresto` renverra aussi vers la policy `restaurant` aussi si c'est bien une instance de `Restaurant`. (Convention over configuration !)

# Tricks si multiuser (devise)

Pour changer le "user" dans la policy, appliquer dans le controlleur d'appel : 
  ```ruby
  private

  def pundit_user
    current_nurse
  end
  ```