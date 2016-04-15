It is possible to run Zen from [Heroku](https://heroku.com/), quickly allowing a free and simple deployment of your application. To do this, sign up for an account with Heroku and download the [toolbelt](https://toolbelt.heroku.com/).

To begin, you must sign into your Heroku account.

```
$ heroku login
Enter your Heroku credentials.
Email: adam@example.com
Password (typing will be hidden):
Authentication successful.
```

Once you have been authenticated you can set up your instance of Zen to run on the Heroku app server.

```
$ git clone https://github.com/lukem512/zen.git
$ cd ./zen
$ heroku create
Creating stark-fog-398... done, stack is cedar-14
http://stark-fog-398.herokuapp.com/ | https://git.heroku.com/stark-fog-398.git
Git remote heroku added
```

You can now make any changes or customisations to Zen. Make sure you edit the [configuration file](Configuration file) to include your database and admin credentials.

To publish your application you must commit the changes to the Heroku git branch.

`$ git push heroku master`

And navigate to your Heroku app by visiting the URL you were given during the previous step (it should look like `http://stark-fog-398.herokuapp.com/`).

If you want to publish your code you can use environment variable to configure your application. A script can be written to do this for you.

```
#! /bin/sh
heroku config:set zenName='Zen'
heroku config:set zenDatabaseUri='mongodb://zen:password@xxx.mlab.com:12345/heroku_xxx'
heroku config:set zenTokenSecret='super_secret_string'
heroku config:set zenAdminUsername='administrator'
heroku config:set zenAdminPassword='super_secure_password'
heroku config:set LANG=en_GB
heroku config:set TZ=Europe/London
```

Happy studying!