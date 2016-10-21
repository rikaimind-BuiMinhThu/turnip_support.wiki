# turnip_support example

### Design database

*Role
  *id
  *name

*User
  *id
  *name
  *login_id
  *role_id
  *password
  *password_confirmation

### Create new rails project

```
rails new turnip_support_example
```

### Configuration
- Add `gem "turnip_support", git: "git@github.com:ThuBM/turnip_support.git"` to `group :test` of your **Gemfile**
- Run

```
bundle install
```