# Link
[Le Wagon Tuto ActionCable](https://kitt.lewagon.com/knowledge/tutorials/action_cable_setup)

[GitHub Repo- tuto full example](https://github.com/lewagon/action_cable_chat)

# How to
0. Initial state

Already existing when the rails project is created (by Le Wagon Minimal template, with PostGreSQL) : 
* app/assets/javascripts/channel (empty folder)
* app/assets/javascripts/application.js (contains 2 //= require)
* app/assets/javascripts/cable.js (contains some require and4 lines of js)
* app/channels/application_cable/channel.rb (contains an ampty channel class)
* app/channels/application_cable/connection.rb (contains an ampty connection class)

1. Generate the channel
```zsh
rails generate channel chat_rooms
```
--> This will create `create  app/channels/chat_rooms_channel.rb`, than contains a class with 2 empty methods : 
* subscribed
* unsubscribed

We have to fullfill the `subscribed` method, and we can delete the `unsubscribed` one :
```ruby
# app/channels/chat_rooms_channel.rb
class ChatRoomsChannel < ApplicationCable::Channel
  def subscribed
    stream_from "chat_room_#{params[:chat_room_id]}"
  end
end
```