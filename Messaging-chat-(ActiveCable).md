# Link
[Le Wagon Tuto ActionCable](https://kitt.lewagon.com/knowledge/tutorials/action_cable_setup)

[GitHub Repo- tuto full example](https://github.com/lewagon/action_cable_chat)

# Principle
* Create a **channel** to centralize the process (done in `app/channels`)
* Having several `client` subscribing this **channel**, they will receive a "notification" at each new event (done in js on the `show page` of the channel).
* Each event to be sent to all `client` must be broadcasted to the **channel** when they are created (done on the message model), the message can refer to a partial that contains the message view (located in views). It is possible to send such event from a background job
* Update the view of the **channel** when we receive a notification that a new message arrived (done in js on the show page of the channel)

# How to

#### 0. Initial state

Already existing when the rails project is created (by Le Wagon Minimal template, with PostGreSQL) : 
* app/assets/javascripts/channel (empty folder)
* app/assets/javascripts/application.js (contains 2 //= require)
* app/assets/javascripts/cable.js (contains some require and4 lines of js)
* app/channels/application_cable/channel.rb (contains an ampty channel class)
* app/channels/application_cable/connection.rb (contains an ampty connection class)

#### 1. Generate the channel
```zsh
rails generate channel chat_rooms
```
--> This will create `app/channels/chat_rooms_channel.rb`, that contains 
```ruby
class ChatRoomsChannel < ApplicationCable::Channel
  def subscribed
    # stream_from "some_channel"
  end

  def unsubscribed
    # Any cleanup needed when channel is unsubscribed
  end
end
```
We have to fullfill the `subscribed` method, and we can delete the `unsubscribed` one :
```ruby
# app/channels/chat_rooms_channel.rb
class ChatRoomsChannel < ApplicationCable::Channel
  def subscribed
    stream_from "chat_room_#{params[:chat_room_id]}"
  end
end
```
#### 2. Subscribe the client to the channel