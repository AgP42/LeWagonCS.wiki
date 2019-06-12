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

# Cleaning DB
> Start by the tables that references the others
```
NurseLanguage.destroy_all --> join table first
Language.destroy_all
Nurse.destroy_all
```
# Image on cloudinary from an URL

```
url = "http://static.giantbomb.com/uploads/original/9/99864/2419866-nes_console_set.png"
article = Article.new(title: 'NES', body: "A great console")
article.remote_photo_url = url
article.save
```
> (remote_photo_url because it's mount_uploader :photo)

# Address with geocoding
> the geocoding is called by the model, nothing to add on the seed file

> but the API limit to 1 call per second, so add some delay between 2 records with address : 
* `sleep(1.2) # for geocode API`

# Seed from scrapping data
> Download them locally first to avoid several call and be faster : `curl https://....... > db/site.html

```
require 'open-uri' # no gem to add
require 'nokogiri' # no gem to add

file = "db/berliner-hebammenliste.html"
html_file = open(file).read
html_doc = Nokogiri::HTML(html_file)
index = 0
count = 0
html_doc.search('.hebamme').each do |element|

  # grab all infos from the html file
  bezirk = element.search('.bezirk').text.strip
  name = element.search('h4').text.strip
  first_name = name.split.first
  last_name = name.split.last
  address = element.search('.address').text.strip
  languages = element.search('.sprachen').text.strip
  specialties = element.search('.cbxgroup').text.strip
  email = element.search('.email').text.strip
  website = element.search('.website').text.strip
  phone = element.search('.phone').text.strip

# add the data on the db at each loop

end
```
