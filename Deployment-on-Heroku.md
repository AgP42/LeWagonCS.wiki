# Links
[Hosting Lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F05-Rails-MC-with-images#source)
[Heroku.com](https://heroku.com/)
# Deployment
* Install Heroku : `wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh`
* Login : `heroku login` --> will ask you to open your browser
* Create an Heroku app : `heroku create $YOUR_APP_NAME --region eu` --> if no name : will generate one
* Let's deploy : `git push heroku master`

* Migrate the db : `heroku run rails db:migrate`
# Usefull commands :
* open in your browser : `heroku open`
* Show the app logs and keep listening : `heroku logs --tail`
* Run the production console : `heroku run rails c`
* Send config keys : `heroku config:set CLOUDINARY_URL=cloudinary://166....` and check with : `heroku config`, or go on their website