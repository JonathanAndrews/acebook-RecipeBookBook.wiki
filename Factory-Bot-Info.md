# Factory Bot in rails

## To set-up:
* Add gem (in development and tests)
* Create a factories.rb doc in spec folder (where you define your factory)
* Create a spec/support/factory_bot.rb doc with 

```
RSpec.configure do |config|
    config.include FactoryBot::Syntax::Methods
end
```

* To create a second user you need to use the syntax 

```
FactoryBot.define do
         # Determine class automatically
         factory :user do
                 name = "Captain Minion"
                 Email = “jj@mail.com”
         end
         # Specific class explicitly
         factory :user_2, class: User do
                  name = "Tony Stark"
                  Email = “TS@mail.com"
         end
 end
```

## Features

* Allows inheritance in factories.
* Provides a sequence funciton 

```
FactoryBot.define do
  sequence :email do |n|
  "person#{n}@example.com"
  end
end
generate :email
  # => "person1@example.com"
generate :email
  # => "person2@example.com"
FactoryBot.rewind_sequences
generate(:email) # "person1@example.com"
```

* Aliases - Factory Bot allows creating aliases for existing factories so that the factories can be reused
```
factory :user, aliases: [:student, :teacher] do
 first_name    "John"
end

factory :notice do
 teacher
 # Alias used teacher for user
 title "Office Hours"
end

factory :notification do
 student
 #Alias used student for user 
 title "Lecture timings"
end
```