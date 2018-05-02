So, you want to contribute to the MSTC app?  Most of the following can also be found in the [README](https://github.com/kmclellan/mstc).

## On This Page
- [Installing MSTC locally for Development](#installing-mstc-locally-for-development)
  * [Requirements](#requirements)
  * [Finally](#finally)
- [Installing MSTC on Heroku](#installing-mstc-on-heroku)
- [Stories/Issues/Tickets](#storiesissuestickets)



Installing MSTC locally for Development
-------------------------------

To give you an idea of what to expext of the current code base, you can [see the latest version running on Heroku](https://mstc.herokuapp.com/) (it is currently extremely basic to say the least).

### Requirements

Before you get started, the following needs to be installed:

  * **Ruby**. Version 2.2.4 (Windows) or 2.3.1 (Linux)
  * [**RubyGems**](http://rubygems.org/)
  * **Bundler**: `gem install bundler`
  * [**Git**](https://help.github.com/articles/set-up-git/)

Grab the code:

```
git clone git://github.com/kmclellan/mstc.git
```

Install the dependancies:

```
cd mstc
bundle install
```

Initiate your development database:

```
bundle exec rake db:create
bundle exec rake db:migrate
```

(Currently there is not a schema to load.)

#### Finally

To view the application run a Rack webserver.  In production this will be Phusion Passenger (simple and reliable deployment).  For development I am currently using Thin.

```
bundle exec thin start
```

Just point your browser to [```localhost:3000```](http://localhost:3000) to view your local development instance.

## Installing MSTC on Heroku

The app has been successfuly [deployed on heroku](https://mstc.herokuapp.com/), using a free account (550 hours free per month), and the repository already contains the basic deployment files.  The Heroku deployment will run in production mode by default which can be useful for final testing.  Please see [Heroku](https://heroku.com/deploy) for more detailed deployment instructions.

You will need to:
* clone the repository to your own GitHub account (if you haven't already), 
* open a free Heroku account, 
* install the Heroku Command Line Interface (Heroku CLI) on your computer, 
* login to your account from the command line (or the website),
* clone the app to your computer,
* Create an Heroku app
  - 'heroku create' - this creates an app on the Heroku system as well as adds it to your repository as a git remote,
  - or use the website and add the git URL to your repo* manually
* Add the Nodejs and Ruby buildpacks (in that order)(use the website or CLI - see below).
* deploy your code to Heroku
* ensure that it is running
* visit the site

You will also need to update the database with the schema.  This isn't as easy as it should be (rails db:create).  I had to load the schema and then migrate the database:

```
heroku run rails db:schema:load --app mstc
heroku run rails db:migrate --app mstc
```

If you have set things up correctly then you will not need to define the app to use.  If not, replace mstc with the name of your app on the Heroku system.

To add the buildpacks via the CLI:

```
heroku buildpacks:add heroku/nodejs
heroku buildpacks:add heroku/ruby
```

*Once the Heroku git remote is added to your local repository, Heroku CLI commands will be directed to the correct heroku app so that you don't have to specify it every time.

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

## Stories/Issues/Tickets

The MSTC team works primarily using Github issues. Head on over to the [issues](https://github.com/kmclellan/mstc/issues) page and look for something you want to work on. (Or, if you have a feature idea/unknown bug, open a new issue!). Before you go ahead and make a new branch, be sure to check out the [project naming conventions](Conventions). 

Now that you've got a fresh branch named after your issue, get coding!

You can find more useful developer resources in the sidebar ->

