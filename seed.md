# Faker
## Docu
[Faker readme](https://github.com/stympy/faker/blob/master/README.md)
## Installation
* `gem 'faker'` on the gem file
* `bundle install`

## Usage
* `require "faker"`
* `first_name = Faker::Name.female_first_name`
* `last_name = Faker::Name.last_name`

# image on cloudinary from an URL

```
url = "http://static.giantbomb.com/uploads/original/9/99864/2419866-nes_console_set.png"
article = Article.new(title: 'NES', body: "A great console")
article.remote_photo_url = url
article.save
```
> (remote_photo_url because it's mount_uploader :photo)