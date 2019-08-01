On this page:
* [Links](Deployment-on-Heroku#links)
* [Deployment/Hosting](Deployment-on-Heroku#deploymenthosting)
* [Send config keys (.env)](Deployment-on-Heroku#send-config-keys)
* [Command line helper](Deployment-on-Heroku#command-line-helper)
* [Specific Deployment](Deployment-on-Heroku#specific-deployment)
  * [ActionCable messaging](Deployment-on-Heroku#actioncable-messaging)
* [Debug](Deployment-on-Heroku#debug-what-can-made-a-deployment-fails)

# Links
[Hosting Lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F05-Rails-MC-with-images#source)

[Heroku.com](https://heroku.com/)
# Deployment/Hosting
## New project
> Be sure your project has a PostgreSQL DB and not SQLite
* Install Heroku : `wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh`
* Login : `heroku login` --> will ask you to open your browser
* Create an Heroku app : `heroku create $YOUR_APP_NAME --region eu` --> if no name : will generate one
* (`git remote -v` to see the remote repos)
* Let's deploy : `git push heroku master`
* Migrate the db : `heroku run rails db:migrate`
## Existing project
* Find Your Heroku Project Name : `heroku list`
> This is display a list of all the Heroku projects you currently have, make sure you see the app name that you want to link with your git repo here.
* Add The Git Remote
  ```
  heroku git:remote -a PROJECT_NAME -r heroku
  ```
> The -a parameter defines the name of your project, e.g. PROJECT_NAME, and the -r parameter defines the name of the git remote you want to use. The default value for the -r parameter is heroku.

* That’s it! You can now push to heroku using the newly added remote : `git push heroku master`
## Push non-master branch
* `git push heroku yourbranch:master`
# Usefull commands :
* open in your browser : `heroku open`
* Show the app logs and keep listening : `heroku logs --tail`
* Run the production console : `heroku run rails c`

# Send config keys 
```zsh
# Add environment variables from `.env`
heroku config:set VARIABLE=value123
```
* `heroku config:set CLOUDINARY_URL=cloudinary://166....` 
* check with : `heroku config`, or go on their website

# Command line helper
```
heroku
Usage: heroku COMMAND [--app APP] [command-specific-options]
Primary help topics, type "heroku help TOPIC" for more details:
  addons     # manage addon resources
  apps       # manage apps (create, destroy)
  auth       # authentication (login, logout)
  config     # manage app config vars
  domains    # manage custom domains
  logs       # display logs for an app
  ps         # manage dynos (dynos, workers)
  releases   # manage app releases
  run        # run one-off commands (console, rake)
  sharing    # manage collaborators on an app
```

# Specific deployment
## ActionCable (messaging)
See end of [this tuto](https://kitt.lewagon.com/knowledge/tutorials/action_cable_setup)

# Debug, what can made a deployment fails
* db to migrate ?
* config key to add ?
