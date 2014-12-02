# Preparing the environment

First, you need to make sure the following is installed correctly on your machine. 

### Instal Ruby and Rails
To install Ruby, and Rails, You can follow [these](http://installrails.com/), or [these](http://www.codelearn.org/blog/how-to-install-ruby-rails-screencasts-linux-mac-windows), or [these](http://guides.railsgirls.com/install/) steps.

### Instal Postgres, NodeJS, and PhantomJS
For installing Postgres, NodeJS, and PhantomJS, follow [these steps](https://github.com/manshar/manshar/wiki/Installing-Postgres,-NodeJS,-and-PhantomJS).

----------

Now, after everything is installed correctly, you can clone the app to your local machine and finish the following final steps...

### Fork Manshar
Fork the repository to your account then clone it to your machine

```sh
git clone https://github.com/USERNAME/manshar.git manshar && cd manshar
```

### Setup the development configurations

```sh
cp backend/.env.sample backend/.env

cp backend/config/database.yml.sample backend/config/database.yml
```

### Install the project dependencies

Installing backend dependencies
```sh
cd backend

gem install bundler

bundle install
```
Installing web-client dependencies
```sh
cd web-client

sudo gem install sass

npm install

bower install
```

### Setup the database
Create postgres role and leave the password empty when prompted
```sh
createuser -P -s -e postgres

cd backend

bundle exec  rake db:create

bundle exec rake db:migrate
```

Optional: Seed the Database with some test data
```sh
bundle exec rake db:seed
```