* create db: `rake db:create`
* migrate db : `rake db:migrate`
* duplicate db(test): `rake db:test:prepare` 
* create new db: config in config/database.yml and file Gemfile(gem 'mysql2').
* create schema all table: `rake db:schema:dump`
* create schema table(Posts): `rails g migration create_Posts` then run: `rake db:migrate`