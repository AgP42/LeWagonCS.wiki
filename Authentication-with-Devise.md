> L'authentification permet de logger des utilisateurs et de restreindre l'accès par méthode entieres d'un controlleur.

# Links
[Authentication & Devise Lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F06-Airbnb-Devise#source)

[How To: Add :confirmable to Users](https://github.com/plataformatec/devise/wiki/How-To:-Add-:confirmable-to-Users)

[How to: Login with FB, Google, ...](https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview)
> for facebook : need an https hosting plan

# Helpers
* `<% user_signed_in? %>` --> return true or false. Can be use with other name that "user" if multiuser
* `<% current_user %>` --> return an instance of the user, or nil

# Multiuser
[Devise multiuser](https://github.com/plataformatec/devise/wiki/How-to-Setup-Multiple-Devise-User-Models)

## routes
```ruby
  devise_for :users, path: 'users', controllers:
    { sessions: "users/sessions" }
  devise_for :nurses, path: 'nurses', controllers:
    { sessions: "nurses/sessions", registrations: 'nurses/registrations',
      passwords: 'nurses/passwords' }
```

## devise_group
* `devise_group :client, contains: [:nurse, :user]` => to be written in any controller

Full example [source](https://www.rubydoc.info/github/plataformatec/devise/Devise%2FControllers%2FHelpers%2FClassMethods:devise_group):
```ruby 
devise_group :blogger, contains: [:user, :admin]

Generated methods:
  authenticate_blogger!  # Redirects unless user or admin are signed in
  blogger_signed_in?     # Checks whether there is either a user or an admin signed in
  current_blogger        # Currently signed in user or admin
  current_bloggers       # Currently signed in user and admin

Use:
  before_action :authenticate_blogger!              # Redirects unless either a user or an admin are authenticated
  before_action ->{ authenticate_blogger! :admin }  # Redirects to the admin login page
  current_blogger :user                             # Preferably returns a User if one is signed in
```
## devise with pundit
to overwrite pundit "user" with another uther than "current_user", do (on the controller where the `authorize xx` is requested: 
```ruby
[...]
  private

  def pundit_user
    current_nurse
  end
```