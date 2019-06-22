# Link
[Le Wagon Tuto ActionCable](https://kitt.lewagon.com/knowledge/tutorials/action_cable_setup)
Refer to the tuto for : 
* scroll the page to last message automatically
* deploy on heroku

[GitHub Repo- tuto full example](https://github.com/lewagon/action_cable_chat)

# Principle
1. Create a **channel** to centralize the process (done in `app/channels`)
2. Having several `client` subscribing this **channel**, they will receive a "notification" at each new event (done in js on the `show page` of the channel).
3. Each event to be sent to all `client` must be broadcasted to the **channel** when they are created (done on the message model), the message can refer to a partial that contains the message view (located in views). It is possible to send such event from a background job
4. Update the view of the **channel** when we receive a notification that a new message arrived (done in js on the show page of the channel)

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
#### 2. Subscribe the client to the channel AND 4. update the page when a message is received
```erb
<!-- app/views/chat_rooms/show.html.erb -->
<!-- ... -->
<% content_for :after_js do %>
  <script>
    // create the subscription and manage the received data
    App['chat_room_<%= @chat_room.id %>'] = App.cable.subscriptions.create(
      { channel: 'ChatRoomsChannel', chat_room_id: <%= @chat_room.id %> },
      {
        // manage the received data (update the page with new data)
        received: (data) => {
          if (data.current_user_id !== <%= current_user.id %>) {
            const messagesContainer = document.querySelector('.messages');
            messagesContainer.insertAdjacentHTML('beforeend', data.message_partial);
            scrollLastMessageIntoView();
          }
        }
      }
    )
  </script>
<% end %>
```

#### 3. Broadcast created messages to the right channel
```erb
# app/models/message.rb
class Message < ApplicationRecord
  after_create :broadcast_message
  # ...

  def broadcast_message
    ActionCable.server.broadcast("chat_room_#{chat_room.id}", {
      message_partial: ApplicationController.renderer.render(
        partial: "messages/message",
        locals: { message: self, user_is_messages_author: false }
      ),
      current_user_id: user.id
    })
  end
end
```
And the partial (that should NOT refer to current_user) :
```erb
<!-- app/views/messages/_message.html.erb -->
<div class="message <%= user_is_messages_author ? "right" : "" %>">
  <%= image_tag message.user.avatar_url, class: "avatar" %>
  <div class="message-content"><%= message.content %></div>
</div>
```