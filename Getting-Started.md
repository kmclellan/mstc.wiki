So, you want to contribute to the MSTC app?  Most of the following can also be found in the [README](https://github.com/kmclellan/mstc).

## On This Page
- [Installing MSTC locally for Development](#installing-mstc-locally-for-development)
  * [Requirements](#requirements)
  * [Finally](#finally)
- [Installing MSTC on Heroku](#installing-mstc-on-heroku)
- [Stories/Issues/Tickets](#storiesissuestickets)



Installing MSTC locally for Development
-------------------------------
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

```
heroku run rails db:schema:load RAILS_ENV=production --app mstc
heroku run rails db:migrate RAILS_ENV=production --app mstc
```

## Stories/Issues/Tickets

The MSTC team works primarily using Github issues. Head on over to the [issues](https://github.com/kmclellan/mstc/issues) page and look for something you want to work on. (Or, if you have a feature idea/unknown bug, open a new issue!). Before you go ahead and make a new branch, be sure to check out the [project naming conventions](Conventions). 

Now that you've got a fresh branch named after your issue, get coding!

You can find more useful developer resources in the sidebar ->

