# Travis CI Setup

## Prerequisites

* Create a Travis account by signining up with your GitHub credentials
* Link your GitHub repository to Travis
* Select the repository that you want to use

## Tell Travis how to build the rails app and set up the test database

create `.travis.yml` file in the root directory

```
language: ruby
rvm: '2.5.0'

before_script:
 - RAILS_ENV=test bundle exec rake db:create
 - RAILS_ENV=test bundle exec rake db:migrate
```

Travis needs to know the language used for the app so that it can build it correctly and the version of the language to use.

Travis also needs to know how to create a test database and migrate to the latest version. This is done before the RSpec tests run so it is declared in the `before_script:` section.

The full list of build options is:

`before_install:`
  * execute all of the commands which need to be executed 
  * before installing dependencies

`install:`
  * install all of the dependencies you need here

`before_script:`
  * execute all of the commands which need to be executed 
  * before running actual tests

`script:`
  * execute all of the commands which should make the build pass or fail
