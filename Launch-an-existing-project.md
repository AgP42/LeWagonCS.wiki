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

# create the db
* `rails db:create`
* `rails db:migrate`
* `rails db:seed`