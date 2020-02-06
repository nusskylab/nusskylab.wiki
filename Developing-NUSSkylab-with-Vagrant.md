
This is the recommended installation procedure in setup using Vagrant. 

_Tested by [Weng Kiat](github.com/wengkiat) as at June 10 2017._

# Prerequisites
For Windows:
1. Install [Vagrant](https://www.vagrantup.com/downloads.html) (version 2.2.6_x86_64)
2. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (version 6.0.6)

For Mac:
1. Install [Vagrant](https://www.vagrantup.com/downloads.html) (version 2.2.7)
2. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) (version 6.0.4)

# Preparation
1. Clone NUSSkylab into your desired directory
```
cd path/to/your-desired-directory                                  # Change directory to the directory you want to clone
git clone https://github.com/nusskylab/nusskylab.git               # Clone NUSSkylab
```
&nbsp;
2. Make sure you have installed [Vagrant](https://www.vagrantup.com/downloads.html) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads). <br>Set up Vagrant.
```
cd path/to/nusskylab  #change directory into the directory of NUSSkylab                                                 
vagrant up            # creates the default user
```
Upon **vagrant up**, let it run while it sets up.

&nbsp;
For **Windows** users, you may need to enable virtualization from your BIOS if you encounter a timeout when running vagrant up (the steps to do so vary from system to system).  If there's a timeout, in the nusskylab directory, open Vagrantfile with a text editor. Look for and add the line **vb.gui = true** so that it looks like this:
```
  config.vm.provider "virtualbox" do |vb|
    vb.name = "nusskylab"
    vb.memory = "1024"
    vb.gui = true
  end
```
This will bring up the VM GUI which may provide more information on the timeout.
<br><br>
&nbsp;
If you see a similar below error log upon completion of **vagrant up**, it means rails is installed and ready to go. <br>
**THIS IS AN ERROR RESULTING FROM TESTING THE VAGRANT FILE, IT WILL NOT AFFECT DEVELOPMENT.** <br>
**If there are other errors please raise an issue and we will look at it.**
```
==> default: /home/vagrant/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/gems/devise-3.5.10/lib/devise/rails/routes.rb:489:in `raise_no_secret_key': Devise.secret_key was not set. Please add the following to your Devise initializer:
==> default:
==> default:   config.secret_key = '912d57f7ce2672164ad1ba1cbfebf9210bcdb8a0bded6a02fb150d20d8a8d1848cf94dec7fbd13ed7544df794df5477956eb86da75a624d80a4320333b5244f2'
==> default:
==> default: Please ensure you restarted your application after installing Devise or setting the key.
```
Note that the secret key shown will differ from here. Use the one that you see on your machine.
Copy the secret key from the above error into 
config/initializers/devise.rb 
```
config.secret_key = '912d57f7ce2672164ad1ba1cbfebf9210bcdb8a0bded6a02fb150d20d8a8d1848cf94dec7fbd13ed7544df794df5477956eb86da75a624d80a4320333b5244f2'
```
config/secrets.yml.
```
development:
  secret_key_base: '912d57f7ce2672164ad1ba1cbfebf9210bcdb8a0bded6a02fb150d20d8a8d1848cf94dec7fbd13ed7544df794df5477956eb86da75a624d80a4320333b5244f2'
```

&nbsp;
<br> Run **vagrant provision** 
```
vagrant provision #ensure you are in the same directory that you run vagrant up
```
&nbsp;
Below shows part of the log you should see if **vagrant provision** is successful
```
==> default: == 20150404163930 CreateUsers: migrating ======================================
==> default: -- create_table(:users)
==> default:    -> 0.0137s
==> default: == 20150404163930 CreateUsers: migrated (0.0137s) =============================
==> default: == 20150405062257 CreateStudents: migrating ===================================
==> default: -- create_table(:students)
==> default:    -> 0.0064s
==> default: -- add_foreign_key(:students, :users)
==> default:    -> 0.0042s
==> default: == 20150405062257 CreateStudents: migrated (0.0108s) ==========================
==> default: == 20150405062431 CreateMentors: migrating ====================================
==> default: -- create_table(:mentors)
==> default:    -> 0.0059s
==> default: -- add_foreign_key(:mentors, :users)
```
&nbsp;
4. Start development with vagrant.
```
cd path/to/nusskylab
vagrant ssh
cd /vagrant
```
&nbsp;
5. Run the server on `0.0.0.0` <br>
Make sure you are in the directory /vagrant after ssh into vagrant.
```
rails server -b 0.0.0.0
```
&nbsp;
You should see the log below if rails is running successfully
```
=> Booting Puma
=> Rails 4.2.2 application starting in development on http://0.0.0.0:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
Puma 2.11.3 starting...
* Min threads: 0, max threads: 16
* Environment: development
* Listening on tcp://0.0.0.0:3000
```
On your browser visit `localhost:3000` to access Skylab. <br> <br>
&nbsp;
6. Sync local folders with vagrant folders so you can make changes locally or in vagrant <br>
**It is recommended to make changes and git pushes locally and use vagrant environment to test your changes since you do not have rails or rake locally**<br>
**Run the rsync-auto command below and your local changes will be immediately changed in vagrant as well, allowing you to test in vagrant whilst making changes locally**


```
Open a new terminal tab
cd path/to/nusskylab   
vagrant rsync-auto     #run the command to sync vagrant folders to the local folder
```
&nbsp;
If rsync is running, you should see the log below in your terminal
```
==> default: Doing an initial rsync...
==> default: Rsyncing folder: /Users/wengkiat/webprojects/nusskylab/ => /vagrant
==> default:   - Exclude: [".vagrant/", ".git/"]
==> default: Watching: /Users/wengkiat/webprojects/nusskylab
```
ℹ️ Changed files do not sync from the vagrant folder to the local folder, quote from [documentation](https://www.vagrantup.com/docs/synced-folders/rsync.html):

`
The rsync synced folder does a one-time one-way sync from the machine running to the machine being started by Vagrant.
`

# Configuring the first ever admin
**DO THESE STEPS WITHIN VAGRANT (ssh vagrant)**

1. For **developers** to load the database with your own fixture data (optional). Run the following in ssh in the /vagrant directory.
```
bundle exec rake db:fixtures:load RAILS_ENV="development"
```
If can't find rake-12.3.1, run **bundle install** and try again.

2. Log in using NUS OpenID at `localhost:3000`. (Click on "Sign in with NUS")

3. Check your `id` in `nusskylab_dev` database, `users` table. Password for nusskylab: nusskylab
```
psql nusskylab -d nusskylab_dev
SELECT * FROM users;
```
&nbsp;

4. Create new entry in `nusskylab_dev` database, `admins` table. **Replace `**id**` with your `id` (which is the number indicated by the "id" column)**
```
INSERT INTO admins VALUES (1, **id** , current_timestamp, current_timestamp, extract(year from current_date));
```
Logout and login again
