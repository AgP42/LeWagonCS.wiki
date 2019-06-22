# Link
[Le Wagon Tuto ActionCable](https://kitt.lewagon.com/knowledge/tutorials/action_cable_setup)

Refer to the tuto for : 
* scroll the page to last message automatically
* deploy on heroku

[GitHub Repo- tuto full example](https://github.com/lewagon/action_cable_chat)

# Principle
1. Create a **channel** to centralize the process (done in `app/channels`)
2. Having several `client` subscribing this **channel**, they will receive a "notification" at each new event (done in js on the `show page` of the channel)
3. Each event to be sent to all `client` must be broadcasted to the **channel** when they are created (done on the message model), the message can refer to a partial that contains the message view (located in views). It is possible to send such event from a background job
4. Update the view of the **channel** when we receive a notification that a new message arrived (done in js on the show page of the channel).
(The update of our view to our own messages is just usual AJAX)

# How to (single user model) - tutorial chat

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
```ruby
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

# How to (multi user model) - MyMidwife chat
#### Structure
* channel
* controller :
  * `requests` controller that centralize the chat_room
    * `show` : display the messaging page
  * `messages` : messages from `user`
    * `create` : create a new message from user to nurse
  * `nurses::messages` : messages from `nurse`
    * `create` : create a new message from nurse to user (exactly the same content, except pundit and devise config)
* model :
  * `request`, has_many :messages
  * `message` (only 1 model for both messages controller) : contains the method to broadcast messages
* views : 
  * `requests`/`show` : the main messaging page that also contains the js to subscribe to the channel and to display the new message **received**
  * `nurses`/`messages`
    * `_message.html.erb` : the partial to display a message created by an **nurse**
    * `create.js.erb` : the ajax to add our **own** new message to the actual `request` view
  * `messages`
    * `_message.html.erb` : the partial to display a message created by an **user**
    * `create.js.erb` : the ajax to add our **own** new message to the actual `request` view
* routes : (nested and namespaced)
```ruby
  resources :requests, only: [:create, :destroy, :show] do
    resources :messages, only: [ :create ]
  end

  namespace :nurses do
    resources :requests, only: [] do
      resources :messages, only: [:create]
    end
  end
```
* db
  * table `requests` (messaging only available when status is accepted)
  ```ruby
  create_table "requests", force: :cascade do |t|
    t.bigint "user_id"
    t.string "status"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
    t.bigint "nurse_id"
    t.index ["nurse_id"], name: "index_requests_on_nurse_id"
    t.index ["user_id"], name: "index_requests_on_user_id"
  end
  ``
  * table `messages`
> `author` is a polymorphism, meaning it can be a `user` or a `nurse`
  ```ruby
  create_table "messages", force: :cascade do |t|
    t.text "content"
    t.bigint "request_id"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
    t.string "author_type"
    t.bigint "author_id"
    t.index ["author_type", "author_id"], name: "index_messages_on_author_type_and_author_id"
    t.index ["request_id"], name: "index_messages_on_request_id"
  end
  ```