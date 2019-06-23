# Links
[Cloudinary hosting lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F05-Rails-MC-with-images#source)

=> Carrierwave, to create the PhotoUploader

=> Cloudinary, to upload and display Images

[**Le Wagon Cheatsheets - Rails image helpers**](https://kitt.lewagon.com/knowledge/cheatsheets/rails_image_helpers)

# Display cloudinary images
## as an image
```ruby
<!-- app/views/articles/index.html.erb -->
<%= cl_image_tag("THE_IMAGE_ID_FROM_LIBRARY",
      width: 400, height: 300, crop: :fill) %>

<!-- for face detection -->
<%= cl_image_tag("IMAGE_WITH_FACE_ID",
      width: 150, height: 150, crop: :thumb, gravity: :face) %>

<%= cl_image_tag @article.photo, height: 300, width: 400, crop: :fill %>
```
[crop modes](http://cloudinary.com/documentation/image_transformations#crop_modes): scale, fit, fill, limit, pad, crop.
## as a background image
```ruby
<div class="card"
  style="background-image: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.2)),
         url('<%= cl_image_path @article.photo, height: 300, width: 400, crop: :fill %>')">
```

# Display image from assets
> to display images located on the assets/images
```ruby
<%= image_tag "logo.png", alt: "Le Wagon", width: 200 %>
``` 