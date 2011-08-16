## Installation
Install 'devise_security_extension' by typing in the console:

`gem install devise_security_extension`

Add in Gemfile line:

`gem 'devise_security_extension'`

## Configuration
* Navigate to the file config / initializers / devise.rb.
* It is filled with comments disabled gem options. Each option has a comprehensive description outlining its functionality.
* Remove the # before the selected functions and / or adjust the action gem.
* Then you have to go to user model class you created by devise generator and replace :securable module to :secure_validatable.