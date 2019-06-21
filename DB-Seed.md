Content on this page :
* [Faker](DB-Seed#faker)
* [Cleaning DB](DB-Seed#cleaning-db)
* [Creating record on DB table](DB-Seed#creating-record-on-db-table)
* [Image on Cloudinary from an URL](DB-Seed#image-on-cloudinary-from-an-url)
* [Address with Geocoding](DB-Seed#address-with-geocoding)
* [From scrapping data](DB-Seed#seed-from-scrapping-data)
* [From YML file](DB-Seed#seed-from-yml-file)
* [Full example](DB-Seed#complex-example)

***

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
```ruby
NurseLanguage.destroy_all --> join table first
Language.destroy_all
Nurse.destroy_all
```
# Creating record on DB table
## Basics
```ruby
puts 'Creating an Admin User...'
User.create!(email: 'admin@example.com', password: 'topsecret', password_confirmation: 'topsecret', first_name: "Agathe", last_name: "Richard-Cristin", due_date: DateTime.new(2019,12,26), address: "Raumerstrasse 11, 10437 Berlin")
```

`District.create!(name: "Mitte", latitude: 52.529846, longitude: 13.365783, radius: 5976)`

`Language.create!(name: "French")`
## Random number of time
```ruby
rand(1..3).times do
  NurseLanguage.create!(nurse: nurse, language: Language.find(Language.first.id + rand(5)))
end
```
## With references to another table
* `nurse = Nurse.create!(first_name: first_name, last_name: last_name)`
* `NurseLanguage.create!(nurse: nurse, language: Language.find(Language.first.id))`


# Image on cloudinary from an URL

```ruby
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

```ruby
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
# Seed from yml file
from : [search lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F09-Airbnb-SMTP#source)
```ruby
require "open-uri"
require "yaml"

file = "https://gist.githubusercontent.com/ssaunier/25920c896baa0e4495fd/raw/9c26ce104c15fc237126bf6b136b8e318368f8ad/imdb.yml"
sample = YAML.load(open(file).read)

puts 'Creating directors...'
directors = {}  # slug => Director
sample["directors"].each do |director|
  directors[director["slug"]] = Director.create! director.slice("first_name", "last_name")
end

puts 'Creating movies...'
sample["movies"].each do |movie|
  Movie.create! movie.slice("title", "year", "syllabus").merge(director: directors[movie["director_slug"]])
end

puts 'Creating series...'
sample["series"].each do |serie|
  Serie.create! serie
end
puts 'Finished!'
```

# Complex example
```ruby
require "faker"

puts 'Seed without any real data'


puts 'Cleaning all databases ...'

NurseDistrict.destroy_all
NurseLanguage.destroy_all
NurseSpecialty.destroy_all
Specialty.destroy_all
District.destroy_all
Language.destroy_all
Unavailability.destroy_all
Message.destroy_all
Request.destroy_all
User.destroy_all
Nurse.destroy_all

puts 'Creating an Admin User...'
User.create!(email: 'admin@example.com', password: 'topsecret', password_confirmation: 'topsecret', first_name: "Agathe", last_name: "Richard-Cristin", due_date: DateTime.new(2019,12,26), address: "Raumerstrasse 11, 10437 Berlin")

sleep(1.2) # for geocode API

puts 'Creating an second User...'
User.create!(email: 'user@example.com', password: 'topsecret', password_confirmation: 'topsecret', first_name: "Bjorn", last_name: "Meisterlinek", due_date: DateTime.new(2020,01,26), address: "Rudi-Dutschke-Strasse 26, 10969 Berlin")

puts 'Creating Berlin Districts...'

District.create!(name: "Charlottenburg-Wilmersdorf", latitude: 52.508466, longitude: 13.273802, radius: 4856)
District.create!(name: "Friedrichshain-Kreuzberg", latitude: 52.502469, longitude: 13.423943, radius: 3854)
District.create!(name: "Lichtenberg", latitude: 52.526786, longitude: 13.500696, radius: 6434)
District.create!(name: "Marzahn-Hellersdorf", latitude: 52.517010, longitude: 13.580785, radius: 4856)
District.create!(name: "Mitte", latitude: 52.529846, longitude: 13.365783, radius: 5976)
District.create!(name: "Neukölln", latitude: 52.439387, longitude: 13.455601, radius: 5178)
District.create!(name: "Pankow", latitude: 52.589093, longitude: 13.436705, radius: 7810)
District.create!(name: "Reinickendorf", latitude: 52.594528, longitude: 13.298950, radius: 6995)
District.create!(name: "Spandau", latitude: 52.538789, longitude: 13.200569, radius: 5212)
District.create!(name: "Steglitz-Zehlendorf", latitude: 52.432836, longitude: 13.241327, radius: 10288)
District.create!(name: "Tempelhof-Schöneberg", latitude: 52.445793, longitude: 13.383043, radius: 7572)
District.create!(name: "Treptow-Köpenick", latitude: 52.429888, longitude: 13.616725, radius: 11290)

puts 'Creating Languages...'

Language.create!(name: "German")
Language.create!(name: "English")
Language.create!(name: "French")
Language.create!(name: "Turkish")
Language.create!(name: "Italian")

puts 'Creating Specialties...'

Specialty.create!(name: "Home birth")
Specialty.create!(name: "Birth in a birth house")
Specialty.create!(name: "Prenatal care")
Specialty.create!(name: "Postnatal care")
Specialty.create!(name: "Birth preparation")
Specialty.create!(name: "Pelvic floor rehabilitation")

puts 'Creating 36 Nurses with Unavailabilities (1 month each), NurseDistrict, NurseLanguage, NurseSpecialty and some Request...'

address = ["Goethestraße 56, 10625 Berlin", "Goßlerstraße 22, 12161 Berlin", "Arnulfstraße 98, 12105 Berlin",
"Bundesring 36, 12101 Berlin", "Tempelhofer Damm 64-78, 12101 Berlin", "Großbeerenstraße 63, 10963 Berlin",
"Lindenstraße 116, 10969 Berlin", "Friedrichstraße 71, 10117 Berlin", "Mohrenstraße 30, 10117 Berlin",
"Husemannstraße 35-17, 10435 Berlin", "Bernauer Str. 25, 13355 Berlin", "Palisadenstraße 36, 10243 Berlin",
"Goethestraße 56, 10625 Berlin", "Goßlerstraße 22, 12161 Berlin", "Arnulfstraße 98, 12105 Berlin",
"Bundesring 36, 12101 Berlin", "Tempelhofer Damm 64-78, 12101 Berlin", "Großbeerenstraße 63, 10963 Berlin",
"Lindenstraße 116, 10969 Berlin", "Friedrichstraße 71, 10117 Berlin", "Mohrenstraße 30, 10117 Berlin",
"Husemannstraße 35-17, 10435 Berlin", "Bernauer Str. 25, 13355 Berlin", "Palisadenstraße 36, 10243 Berlin",
"Goethestraße 56, 10625 Berlin", "Goßlerstraße 22, 12161 Berlin", "Arnulfstraße 98, 12105 Berlin",
"Bundesring 36, 12101 Berlin", "Tempelhofer Damm 64-78, 12101 Berlin", "Großbeerenstraße 63, 10963 Berlin",
"Lindenstraße 116, 10969 Berlin", "Friedrichstraße 71, 10117 Berlin", "Mohrenstraße 30, 10117 Berlin",
"Husemannstraße 35-17, 10435 Berlin", "Bernauer Str. 25, 13355 Berlin", "Palisadenstraße 36, 10243 Berlin"
]

description = ["I've been a midwife for 10 years. I offer pretty much every form of obstetrics. It is important for me to accompany mother and child for a few weeks after the birth and to teach the parents how to behave.", "I am a midwife since 2005, I travel a lot in Asia to learn ancestry natural birth method. It is always my pleasure to be at parents side for such an important moment of life.", "Hello dear parents, I am very happy to be able to offer you my services as an independent midwife. I am experienced with birth in birth house and I will be able to help you for the breast feeding. Looking forward to receive your requests.", "Nothing can compare to the joy of supporting a family in this journey, that is why I decided to become a midwife 5 years ago and supported hundreds of families. Please contact me.", "My 15 years of experience in Berlin have given me the best preparation to face any challenging birth. My main specialties is to accompany parents for multiple births. If it is your case, please let's talk !", "Being a midwife for me is protecting the special bond of a mother and her baby since the very first moment.", "I have medical experience and I am a certified doula on top on my midwife accreditation. Let's live the miracle of life together.", "I am a trained physical therapist and a mother. I will help you be the best mother you can be.", "I am a certified Doula with experience in water birth at home, I believe in creating a safe environment for mother and baby.", "Giving birth is a technique, and it can be the most pleasurable experience in your life. I will train you !", "Breastfeeding is about connection and love, as a midwife I have worked with woman to create and strength that bond. I will love to be at your side for this very specific moment of your life.", "Dear parents, I will be pleased to be at your side through the process of birth, I can help you for the birth preparation, the prenatal care and postpartum care thanks to yoga knowledge. Looking forward to meet you.", "I am a midwife since 7 years. I know nearly every form of obstetrics. Without a doubt I accompany mother and child for a few weeks after the birth and to teach the parents how to behave.", "I am a midwife since 1999, I travel a lot in Afrika to learn ancestry natural birth method. It is always my pleasure to be at parents side for such an important moment of life.", "Hi parents, I am happy to be able to offer you my services as an independent midwife. I am experienced with birth in birth house and I will be able to help you for the breast feeding. Looking forward to receive your requests.", "Please contact me. Nothing can compare to the joy of supporting a family in this journey, that is why I decided to become a midwife 5 years ago and supported hundreds of families.", "My 9 years of experience in Hamburg and Berlin have given me the best preparation to face any challenging birth. My main specialties is to accompany parents for multiple births. If it is your case, please let's talk !", "To be a midwife for me is protecting the special bond of a mother and her baby since the very first moment.", "I am a certified doula on top on my midwife accreditation and I have some medical experience. Let's live the miracle of life together.", "Im a mother myself and I am a trained physical therapist. I will help you be the best mother you can be.", "I believe in creating a safe environment for mother and baby. Also I am a certified Doula with experience in water birth at home.", "Having a baby can be the a wonderful experience in your life. I will train you !", "I will love to be at your side for this very specific moment of your life. Breastfeeding is about connection and love, as a midwife I have worked with woman to create and strength that bond.", "I would loved to be next to you through the special moment of birth, I can help you for the birth preparation, the prenatal care and postpartum care thanks to yoga knowledge. Looking forward to meet you.", "I've been a midwife for 10 years. I offer pretty much every form of obstetrics. It is important for me to accompany mother and child for a few weeks after the birth and to teach the parents how to behave.", "I am a midwife since 2005, I travel a lot in Asia to learn ancestry natural birth method. It is always my pleasure to be at parents side for such an important moment of life.", "Hello dear parents, I am very happy to be able to offer you my services as an independent midwife. I am experienced with birth in birth house and I will be able to help you for the breast feeding. Looking forward to receive your requests.", "Nothing can compare to the joy of supporting a family in this journey, that is why I decided to become a midwife 5 years ago and supported hundreds of families. Please contact me.", "My 15 years of experience in Berlin have given me the best preparation to face any challenging birth. My main specialties is to accompany parents for multiple births. If it is your case, please let's talk !", "Being a midwife for me is protecting the special bond of a mother and her baby since the very first moment.", "I have medical experience and I am a certified doula on top on my midwife accreditation. Let's live the miracle of life together.", "I am a trained physical therapist and a mother. I will help you be the best mother you can be.", "I am a certified Doula with experience in water birth at home, I believe in creating a safe environment for mother and baby.", "Giving birth is a technique, and it can be the most pleasurable experience in your life. I will train you !", "Breastfeeding is about connection and love, as a midwife I have worked with woman to create and strength that bond. I will love to be at your side for this very specific moment of your life.", "Dear parents, I will be pleased to be at your side through the process of birth, I can help you for the birth preparation, the prenatal care and postpartum care thanks to yoga knowledge. Looking forward to meet you."]

index = 0
36.times do

  index += 1
  index = 1 if index > 36

  first_name = Faker::Name.female_first_name
  last_name = Faker::Name.last_name

  nurse = Nurse.new(first_name: first_name, last_name: last_name,
    email: "#{first_name}.#{last_name}@example.com", password: 'topsecret', password_confirmation: 'topsecret',
    address: address[index - 1], phone: Faker::PhoneNumber.cell_phone, description: description[index - 1])
  nurse.remote_profile_pic_url = "db/seed_img/seed_img_#{index}.jpg"
  nurse.save

  rand(1..3).times do
    NurseLanguage.create!(nurse: nurse, language: Language.find(Language.first.id + rand(5)))
  end
  # Add german to all midwives if not yet done by the random loop
  NurseLanguage.create!(nurse: nurse, language: Language.find(Language.first.id)) unless nurse.languages.include?(Language.find(Language.first.id))

  rand(3..4).times do
    NurseDistrict.create!(nurse: nurse, district: District.find(District.first.id + rand(11)))
  end

  5.times do
    speci = Specialty.find(Specialty.first.id + rand(6))
    unless nurse.specialties.include?(speci)
      NurseSpecialty.create!(nurse: nurse, specialty: speci)
    end
  end
  Unavailability.create!(start_date: DateTime.new(2019, index, 01), end_date: DateTime.new(2019, index, 28), nurse: nurse) unless index > 12

end
```
