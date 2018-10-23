# Travis CI Setup

create `.travis.yml` file in the root directory

```
language: ruby
rvm: '2.5.0'

before_script:
 - RAILS_ENV=test bundle exec rake db:create
 - RAILS_ENV=test bundle exec rake db:migrate
```

Travis needs to know the language used for the app so that it can build it correctly and the version of the language to use.

Travis also need to know how to create a test database and migrate to the latest version. This is done before the rspec tests run so it is declared in the `before_script:` section.

