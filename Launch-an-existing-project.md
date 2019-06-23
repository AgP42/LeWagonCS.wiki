On this page : 
* [Set up your computer](Launch-an-existing-project#set-up-your-computer)
* [Install rails on the correct version](Launch-an-existing-project#Install-rails-on-the-correct-version)
* [Clone the project from Github](Launch-an-existing-project#Clone-the-project-from-Github)
* [Install the gem](Launch-an-existing-project#Install-the-gem)
* [Install the npm js package](Launch-an-existing-project#Install-the-npm-js-package)
* [Init your .env file](Launch-an-existing-project#init-your-env-file-with-needed-key-if-any)
* [Set up the DB](Launch-an-existing-project#Set-up-the-DB)

# Set up your computer
[https://github.com/lewagon/setup/blob/master/UBUNTU.md](Le Wagon Setup)
ou : 
[Le Wagon post bootcamp setup](https://github.com/lewagon/setup/blob/master/second-setup/OSX.md)
> Take care to install the correct ruby version ! (Mymidwife : 2.5.3)

# Install rails on the correct version 
`gem install rails -v 5.2 `

# clone the project from Github
* Create the folder with `mkdir`
* On on it and clone with `git clone xxxxxxxxxx` avec xxxxxxxxx the ssh clone path given on github

# install the gem
> `bundle`

(follow the update instruction if any)

# install the npm js package
> `yarn`

(follow the link to install yarn if needed)

# init your .env file with needed key if any
> see : [Good-practices#env-file-for-secret-keys](https://github.com/AgP42/LeWagonCS/wiki/Good-practices#env-file-for-secret-keys)

# Set up the db
* `rails db:create`
* `rails db:migrate`
* `rails db:seed`