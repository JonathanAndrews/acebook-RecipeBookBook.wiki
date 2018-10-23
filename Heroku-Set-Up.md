# Heroku Set Up

* Create a Heroku account
* Install the Heroku command line tools `brew install heroku/brew/heroku`
* Create the Heroku application `heroku create app-name`
* Push the app code to Heroku `git push heroku master`
* Create the app database on Heroku `heroku run rake db:migrate`
* Open the app on Heroku `heroku open`

You may need to login via the Heroku command line interface (CLI) at ant point:

`heroku login`

On the Heroku website, go to your app console and take a look at the deploy options.

From there, you can connect to GitHub via the Heroku integration. Select the option to automatically deploy the app to Heroku only when the build passes the Travis build tests.