# turnip_support example

### Design database

* Role 
  * id
  * name

* User
  * id
  * name
  * login_id
  * role_id
  * password
  * password_confirmation

### Create new rails project

```
rails new turnip_support_example
```

- Create models
```
rails generate scaffold Role name:string
rails generate scaffold User name:string login_id:string role:references password:string password_confirmation:string
```

- Run
```
rake db:create
rake db:migrate
rails s
```

- Open your browser and access to [http://localhost:3000/roles](http://localhost:3000/roles) to check.

### Configuration
- Add `gem "turnip_support", git: "git@github.com:ThuBM/turnip_support.git"` to `group :test` of your **Gemfile**
- Run

```
bundle install
bundle exec rake turnip_support init
```

### Create test case with google spread sheet

- Create a spread sheet with content like below spread sheet
https://docs.google.com/spreadsheets/d/1IHXpmlxUbkioauITZNgtFoYzlixHh1yKzsbD1w1aQ6Y/edit?usp=sharing

- Create file `config.json`
Follow [This tutorial](https://github.com/gimite/google-drive-ruby/blob/master/doc/authorization.md)
Result is a file has content:

```
{
 "client_id": "xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com",
 "client_secret": "xxxxxxxxxxxxxxxxxxxxxxxx"
}
```

- Move this file to folder `spec/configs`
- Create `spec/configs/list_user.yml` file with below content:
```

```