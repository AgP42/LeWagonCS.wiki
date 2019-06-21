> Usage is the same than `params` but with `session`

> We never know when the cookie will be deleted by the browser/user, so to be used only for non-critical and temporal datas

### Save data on cookie
On the controller : 
```ruby
def create
   session[:selection] ||= Array.new        # create a new array :selection if not existing yet
   session[:selection] << params[:nurse_id] # add the data on the array
   redirect_back(fallback_location: root_path) # very bad looking, should be ajax to avoid reload
end
```

### Delete data on cookie
On the controller : 
```ruby
session[:selection].delete(params[:nurse_id]) # delete only one value on the array :selection
session[:selection] = []                      # empty the array
```

### Read & use cookie data
On the controller : 
```ruby
selected_ids = session[:selection]
```
On the view : 
```erb
<% if session[:selection].nil? || session[:selection].empty? %>
  [...]
<% else %>
  <% selected_nurses = [] %>
  <% session[:selection].each do |nurse_id| %>
  <% selected_nurses << Nurse.find(nurse_id) %>
<% end %>
```
