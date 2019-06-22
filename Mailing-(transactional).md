# Link

[Mailing lecture](https://kitt.lewagon.com/knowledge/lectures/06-Projects%2F04-Background-jobs#source)

# How to
#### 1. Configuration
* Presence by default of `app/mailers/application_mailer.rb` : to be configured with sender email address
* Generate other mailer :
This will generate a mailer `UserMailer` with 1 email `welcome` :
```zsh
rails generate mailer UserMailer welcome
#      create  app/mailers/user_mailer.rb
#      invoke  erb
#      create    app/views/user_mailer
#      create    app/views/user_mailer/welcome.text.erb
#      create    app/views/user_mailer/welcome.html.erb
```
#### 2. Request email to be sent

Everywhere you want (on a model, on a controller, ...) : 
```ruby
UserMailer.with(user: User.first, discount: true).welcome.deliver_now
UserMailer.with(user: User.first).welcome.deliver_later
```
On the model for example: 
```ruby
class User < ApplicationRecord
  after_create :send_welcome_email

  private

  def send_welcome_email
    UserMailer.with(user: self).welcome.deliver_now
  end
end
```
#### 3. User Mailer
> The request goes to the mailer that grab the `.with` data with `params`
```ruby
# app/mailers/user_mailer.rb

class UserMailer < ApplicationMailer
  def welcome
    @user = params[:user] # Instance variable => available in view
    mail(to: @user.email, subject: 'Welcome to Le Wagon')
    # This will render a view in `app/views/user_mailer`!
  end
end
```
> And it call the view of the email
#### 4. View
> HTML but also text to be configured !

> on HTML, it has to be a full file, including header and style
```erb
<!-- app/views/user_mailer/welcome.html.erb -->

<p>Hi <%= @user.email %>,</p>

<p>Today we'll talk about SMTP and Postmark!</p>

<p>See ya!</p>
```
