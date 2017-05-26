The recommended installation procedure in setup using Vagrant has not been updated for newer versions of OS X. While a fix is being worked on, this is an installation guide to help you run the app on your local machine.

_Tested by [Justin](github.com/njyjn) as at May 26 2017._

# Prerequisites
- Homebrew
- (via brew) `postgres`

# Preparation
1. Install Gems, install DB.
```
bundle install                                      # installs all required gems
initdb path/to/new-folder-name-for-db               # initializes a new db cluster
postgres -D path/to/new-folder-name-for-db          # initializes the created database
```

- You may encounter a Puma installation error during `bundle install` on macOS El Capitan and later. Refer to this: https://github.com/puma/puma/issues/783 for fix. (Remember to change version)
- Same for CapybaraWebKit. Refer here: https://github.com/thoughtbot/capybara-webkit/wiki/Installing-Qt-and-compiling-capybara-webkit#macos-sierra-1012-el-capitan-1011-and-yosemite-1010

&nbsp;
2. Open a new Terminal window. Now we will create a new user nusskylab.

```
psql postgres                                                         # enters the psql console for database postgres
create user nusskylab with createdb login password 'nusskylab';       # creates the default user
```
&nbsp;
3. Swap out to the nusskylab repo folder and populate the db.
```
cd path/to/nusskylab
bundle exec rake db:create
bundle exec rake db:migrate
```
&nbsp;
4. Run the server on `0.0.0.0`
```
rails server -b 0.0.0.0
```

# Configuring the first ever admin
1. Log in using NUS OpenID at `0.0.0.0:3000`.

2. Check your `id` in `nusskylab_dev` database, `users` table.
```
psql -d nusskylab_dev
SELECT * FROM users;
```
&nbsp;
3. Create new entry in `nusskylab_dev` database, `admins` table. **Replace `user_id` with your user `id` referenced previously.**
```
INSERT INTO admins VALUES (1, **user_id** , current_timestamp, current_timestamp, extract(year from current_date));
```

# Up and running
```
postgres -D nusskylab-db         # start the db instance
rails server -b 0.0.0.0          # start the rails server
```

On your browser visit `0.0.0.0:3000` to access Skylab.