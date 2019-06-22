# links
> Sortcut Sublim : lt + tab
### simple links (GET)
* `<%= link_to ANCHOR_TEXT, ANCHOR_URL %>`
* Links : `<%= link_to "Know more about us", about_path %>` 

### delete
* `<%= link_to "Delete", restaurant_path(restaurant),`
      `method: :delete,`
      `data: { confirm: "Are you sure?" } %>`


# images
* `<%= image_tag "logo.png", alt: "Le Wagon", width: 200 %>` --> to display images located on the assets/images
* `<%= cl_image_tag @article.photo, height: 300, width: 400, crop: :fill %>` --> to display images located on cloudinary

# date format
* `<%= l(message.created_at, :format => :long) %>` or `short`