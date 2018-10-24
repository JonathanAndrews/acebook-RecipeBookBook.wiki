# What is devise?
Devise is a flexible authentication solution for Rails based on Warden.

## Modules:
Database authanticatable, Omniauthable, Confirmable, Recoverable, Registrable, Rememberable, Validatable, etc...

## Getting started 

### Add Devise gem 

- Add `gem 'devise'` to your Gemfile
- Run `bundle install`

### Set up and configure devise in your app 
 
- Run the generator : `rails generate devise:install` --> This will install an initializer which describe all of Devise's configuration options.
  - At this point, a number of instructions will appear in the console. Among these instructions, you'll need to set up the default URL options for the Devise mailer in each environment. ex in `config/environments/development.rb`:
   `config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }`
  - In `config/environments/test.rb`:
   `  config.action_mailer.default_url_options = { :host => "test.yourhost.com" }`

- In `app/views/layouts/application.html.erb` add the following code right before ` <%= yield %>` : 
 ``` 
<% if notice %>
  <p class="alert alert-success"><%= notice %></p>
<% end %>
<% if alert %>
  <p class="alert alert-danger"><%= alert %></p>
<% end %>
```
- In `app/views/ideas/show.html.erb` and `app/views/comments/show.html.erb` remove: 
```
<p id="notice"><%= notice %></p>
```

### Setup the user model

- Run ` rails generate devise user` : 
  - This will create a model and configure it with the default Devise modules.
  - It will also configures your config/routes.rb file to point to the Devise controller

- Run ` rails db:migrate`
- Restart your application to avoid running into strange errors.

### Create your first user 

Now that you have set everything up you can create your first user. Devise creates all the code and routes required to create accounts, log in, log out, etc.

Go to  `http://localhost:3000/users/sign_up`

### Add sign-up and login links

- In `app/views/layouts/application.html.erb` add:
```
<p class="navbar-text pull-right">
<% if user_signed_in? %>
  Logged in as <strong><%= current_user.email %></strong>.
  <%= link_to 'Edit profile', edit_user_registration_path, :class => 'navbar-link' %> |
  <%= link_to "Logout", destroy_user_session_path, method: :delete, :class => 'navbar-link'  %>
<% else %>
  <%= link_to "Sign up", new_user_registration_path, :class => 'navbar-link'  %> |
  <%= link_to "Login", new_user_session_path, :class => 'navbar-link'  %>
<% end %>
</p>
```
- In `app/controllers/application_controller.rb` add after `protect_from_forgery with: :exception`:

 ```
  before_action :authenticate_user!
```

And that's it!

