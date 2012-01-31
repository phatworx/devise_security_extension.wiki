## Installation
Install 'devise_security_extension' by typing in the console:

`gem install devise_security_extension`

or add to Gemfile:

`gem 'devise_security_extension'`

## Configuration
* Navigate to the file `config/initializers/devise.rb`.
* It is filled with comments disabled gem options. Each option has a comprehensive description outlining its functionality.
* Remove the # before the selected functions and / or adjust the action gem.
* Then you have to go to user model class you created by devise generator and replace `:securable` module to `:secure_validatable`.

## Change the passwords after the time limitation

### Necessary migration

After this you must add a column to hold the date of the password change to an array of user and array of  passwords obsolete.

For this purpose, we create the following migrations:

`rails g migration add_password_changed_at_to_{TableNameThatStoresUsers} password_changed_at:datetime`

`rails g migration password_archives`

The last migration must be completed

```ruby
class CreatePasswordArchives < ActiveRecord::Migration
  def self.up
    create_table :old_passwords do |t|
      t.string   :encrypted_password, :null => false, :limit => 128
      t.string   :password_salt
      t.integer  :password_archivable_id, :null => false
      t.string   :password_archivable_type, :null => false
      t.datetime :created_at
    end
    add_index :old_passwords, [:password_archivable_type, :password_archivable_id], :name => :index_password_archivable
  end
  def self.down
    drop_table :old_passwords
  end
end
```

Finally, write to the console:

`rake db:migrate --trace`

### Setting models

The last thing we need to do is set the user model to support multiple modules aging passwords.

* The model file add modules `:password_archivable, :password_expirable`
