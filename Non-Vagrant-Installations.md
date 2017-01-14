The recommended installation procedure in setup using Vagrant has not been updated for newer versions of OS X. While a fix is being worked on, this is an installation guide to help you run the app on your local machine.

**!! Currently incomplete.**

# Prerequisites
- Homebrew
- (via brew) `postgres`

# Preparation
1. Install Gems, create/migrate DB.
```
bundle install
bundle exec rake db:create
bundle exec rake db:migrate
```

2. Run the server on `0.0.0.0`
```
rails server -b 0.0.0.0
```

# Database
1. Create new postgres db directory. I recommend using `nusskylab-db` in the same directory. This is done by running
```
postgres -D path/to/directory
```
_Note: This configuration calls for manual boot. If you'd like postgres to boot everytime you start your computer, follow the instructions [here](https://chartio.com/resources/tutorials/how-to-start-postgresql-server-on-mac-os-x/)._

# Configuring the first ever admin
1. Log in using NUS OpenID at `0.0.0.0:3000`.

2. Check your `id` in `nusskylab_dev` database, `users` table.
```
psql -d nusskylab_dev
SELECT * FROM users;
```

3. Create new entry in `nusskylab_dev` database, `admins` table. **Replace `user_id` with your user `id`.**
```
psql -d nusskylab_dev
INSERT INTO admins VALUES (1, user_id, current_timestamp, current_timestamp, extract(year from current_date));
```

# Up and running
```
postgres -D nusskylab-db    # start the db instance
rails server -b 0.0.0.0     # start the rails server
```

On your browser visit `0.0.0.0:3000` to access Skylab.